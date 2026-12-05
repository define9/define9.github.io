+++
title = "Sparrow Proxy Panel：把代理节点运维做成两条命令和一组 MCP 工具"
date = 2026-12-05T22:00:00+08:00
path = "2026/12/05/sparrow-proxy-panel"

[taxonomies]
tags = ["教程", "服务器配置"]
+++

自建代理服务，搭起来不难，难的是后面那堆琐事：每台节点手装内核、手改配置、手发证书；面板显示节点在线，实际内核早就起不来了；想改个套餐或发张优惠券，还得在后台一层层点菜单。Sparrow Proxy Panel 想解决的正是这部分。

项目地址：<https://github.com/sparrow-proxy/sparrow-proxy-panel>。当前面板版本还是 v0.1.0，Agent 到 0.3.0，能跑通真实流量，但离“开箱即用的商业面板”还有距离。下面按 README 和 docs 里的实现状态来写，不做额外拔高。

## 它解决什么问题

它把自己定位成**自托管代理服务运营面板**，拆成两个角色：

- **Panel**：管售卖、配额、订阅、节点和后台运营。
- **Agent**：装在每台代理节点上，拉配置、守内核、报状态。

控制面和数据面是分开的：Panel 不承载用户流量，只下发“意图”；真正跑 sing-box / Xray 的是节点上的 Agent。这样面板挂了，已下发的节点配置仍然继续工作，面板本身也不需要大带宽出口。

和常见的“面板 + 后端节点程序”相比，它有两个比较有辨识度的点：节点接入尽量零配置，以及把后台动作暴露成 MCP 工具交给本地 Agent 操作。

## 整体架构

技术栈不复杂：

- Next.js 16 全栈应用：页面和 `/api/v1` 在同一个进程里。
- PostgreSQL 17：唯一有状态组件，业务数据、会话、审计、定时任务记录都在这里。
- Go 1.24 单静态二进制 Agent：部署在节点上，管理 sing-box / Xray 进程。
- Docker 部署：数据库、应用、HTTPS 都可以在容器里，宿主机只需要 Docker。

请求链路大致是：

```text
浏览器 / 订阅客户端
        │ HTTPS
        ▼
Panel（Next.js 16，页面 + API + 定时任务）
        │ Drizzle
        ▼
PostgreSQL 17
        ▲
        │ HTTPS + HMAC 签名
        ▼
Agent（Go，每台节点一个）──► sing-box / Xray
```

Panel 侧有几种独立的鉴权边界：用户端会话、管理端会话 + RBAC、Agent 的 HMAC 签名、插件 token，以及给 MCP 用的 `spm_` 凭据。定时任务目前主要跑三个：流量落库、订阅过期、节点健康检查，用 PostgreSQL advisory lock 做多副本去重。

订阅输出是纯文本 route handler，支持 clash / v2ray / sing-box 三种格式。节点配置由面板渲染成完整 JSON 后下发，Agent 不再往里面注入本机参数，减少“面板以为的配置”和“节点实际配置”不一致的机会。

![Sparrow 架构示意：本地 Agent 通过 MCP 操作 Panel，Panel 再用 HMAC 管节点](images/architecture.svg)

## 亮点一：节点零配置

传统做法是登机器、装内核、改 JSON、发证书，最后 `systemctl status` 看到 running 就当作在线。Sparrow 把节点接入压到两条命令：

```bash
# ① 装 Agent + 内核，不需要令牌，重复执行等于升级
curl -fsSL https://panel.example.com/agent/install.sh | sudo sh -s -- \
  --url https://panel.example.com --no-register --no-start

# ② 用一次性令牌注册到面板，然后启动
sudo sparrow-agent register --url https://panel.example.com --token <令牌> \
  && sudo systemctl restart sparrow-agent
```

注册令牌 24 小时内有效，用一次作废。装完之后基本不用再登节点：

- Agent 每 30 秒心跳一次，超过 90 秒没心跳判定离线。
- 内核重启后会等 1.5 秒做探活，起不来就把内核输出随心跳上报，不再“假在线”。
- 配置有版本号，没变化时返回 304，不反复下发。
- 内核由 Agent 自己安装和升级，二进制从 GitHub Release 拉取并校验 sha256；面板只代理发布元信息和中转下载。
- 面板可以下发重启内核、升级内核、升级 Agent 等运维命令，Agent 通过长轮询执行并回执。

这里有个实际部署时很容易踩的坑：**面板和节点在同一台机器上时，443 会被面板的 Caddy 占着**，内核会报 `bind: address already in use`。去节点详情页把接入端口改成 8443 之类，并确认云厂商安全组放行。`ufw` 关着不代表端口就通了，安全组是前置的。

![节点详情：接入端口、运维命令、心跳状态与最近事件](images/node-detail.png)

另外，`deploy/.env` 里的 `MASTER_KEY` 一定要单独备份。节点私钥、插件密钥都用它加密，丢了以后数据库里的密文解不开，节点只能重新注册。

## 亮点二：MCP 运维

这是它比较特别的地方：后台管理动作不是只能点网页，而是暴露成了 41 个 MCP 工具，交给 OpenCode、Claude Desktop 这类本地 Agent 调用。

端点是无状态的 Streamable HTTP：

```text
POST https://panel.example.com/api/v1/mcp
Authorization: Bearer spm_<你的 token>
```

几个安全上的约束做得比较克制：

- MCP 默认关闭，需要先在后台设置里启用。
- 凭据是独立的 `spm_` token，不复用浏览器会话，也不复用用户 PAT。
- 工具权限取 **Token scopes ∩ 账号角色权限点**，Token 只勾必要域，默认可以只读。
- 删除、退款这类破坏性操作必须传 `confirm: true`，否则直接 422。
- 所有写操作进审计日志，标记 `via = 'mcp'`。
- 每个 Token 每分钟最多 120 次调用，超限返回 429 和重试秒数。

![MCP 设置页：启用服务、按权限点创建 Token](images/mcp-settings.png)

工具覆盖优惠券、商品、订单、订阅、节点、节点组/证书、用户和概览统计。比如一句“新增一张元旦 8 折优惠券，10 张”，Agent 可以落到 `coupon_create`；查节点、改订阅、看收入也都有对应工具。

OpenCode 的接入配置大致是这样，Token 走环境变量，不要写进仓库：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "sparrow-panel": {
        "type": "remote",
        "url": "https://panel.example.com/api/v1/mcp",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:SPARROW_MCP_TOKEN}" }
      }
    }
  }
}
```

`oauth` 必须显式设为 `false`：MCP 客户端碰到 401 会尝试走 OAuth，而这个端点只接受静态 Token。

插件安装、支付网关密钥、角色权限维护、`/setup` 初始化、Agent 通信这些域没有暴露成工具。这些要么是不可逆的部署动作，要么会绕过凭据隔离，不交给 Agent 更稳妥。

## 最简部署

### 面板（1 台）

宿主机只需要 Docker。数据库、应用、HTTPS 都在容器里。

```bash
# ① 装环境（Docker + compose + git），可选 --swap / --firewall / --ipv6
ssh root@<服务器> 'bash -s -- --swap' < deploy/bootstrap.sh

# ② 拉代码 + 起服务（自动生成 .env 密钥、自动申请证书）
git clone https://github.com/sparrow-proxy/sparrow-proxy-panel.git /opt/sparrow/app
cd /opt/sparrow/app/deploy && sudo ./up.sh --domain panel.example.com
```

然后打开 `https://panel.example.com/setup`，用 `.env` 里的 `SETUP_TOKEN` 创建管理员：

```bash
sudo grep SETUP_TOKEN /opt/sparrow/app/deploy/.env
```

部署变体也留了口子：

```bash
# 已有统一 Caddy/Nginx：只跑 DB + 面板，面板监听 127.0.0.1:3000
sudo ./up.sh --no-caddy --domain panel.example.com

# 升级：git pull → pg_dump 备份 → 重建 → 等健康 → 打印回滚命令
cd /opt/sparrow/app/deploy && sudo ./update.sh
```

`update.sh` 会先备份数据库到 `/var/backups/sparrow/`，迁移失败时面板不会启动。回滚思路是切回上一个 commit 后强制重建；数据库迁移一般不可逆，需要时用升级时的备份恢复。

### 节点（N 台，每台 2 条命令）

在面板「节点管理 → 新建节点」里创建节点，页头「安装 Agent」弹窗会给出带令牌的命令，复制到节点上执行即可。也就是上面“亮点一”里的那两条。

面板和节点同机时，记得改接入端口；跨机部署则确认安全组放行对应端口。

## 能力与限制

### 已经能用的

- 注册登录、RBAC、邮箱验证、找回密码、站点初始化向导。
- 商品、订单、订阅；演示支付可用，易支付渠道配置入口已有。
- 订阅输出三种格式，Clash 侧有 10 组分流规则模板：节点选择、自动选择、AI 服务、流媒体、Telegram、哔哩哔哩、苹果服务、微软服务、国内直连、广告拦截。
- 协议矩阵：vless / vmess / trojan 支持 tcp、ws、grpc、http 与 none / tls / reality 的组合；shadowsocks 只支持 tcp 且无 TLS；hysteria2、tuic 必须 TLS，不支持传输层和 REALITY。
- REALITY 密钥对由面板生成，私钥用 `MASTER_KEY` 加密落库，可以在详情页轮换。
- TLS 证书内容直接内联进内核配置；没绑证书时自动自签，客户端跳过校验。
- 节点监控、内核报错回传、远程重启/升级、Agent 自更新。
- MCP 运营端点，41 个工具。

![用户端概览：套餐、剩余流量、在线设备与三种订阅格式](images/dashboard.png)

### 当前明确的限制

- **per-user 流量统计暂时不可用**。sing-box 的 Clash API `/connections` 返回的 `metadata` 里没有 `user` / `email`，Agent 按用户归并时拿不到数据，真机实测 `traffic_logs` 为空，订阅里的“已用流量”恒为 0。也就是说，基于流量的配额、限速、超量停机目前跑不通。Xray 侧有统计实现，但还没有真机联调。
- **设备数限制、IP 白名单还没有在节点侧生效**。
- **真实支付网关未对接**。现在能用的是演示结算和易支付渠道配置；下单跳转、MD5 验签、异步回调幂等、对账这些还没有完成，不能直接拿来对外收钱。
- **外部插件安装未实现**，安装接口会明确返回 501，不假装成功。
- 2FA、Telegram 通知、CI/CD、多租户、工单、多币种等都在 roadmap 里，尚未落地。
- 架构是单机单体，不引入 Redis / MQ。需要扩容时先加索引、分区，再考虑多副本；多副本后的限流计数目前也还是进程内实现。

所以它现在的状态更像“能部署、能跑通真实节点、能演示完整售卖链路，但计费和流量配额还没收口”的早期项目。README 里也写得很直白：进度以 `docs/roadmap.md` 为唯一记录。

## 适合谁

比较适合：

- 喜欢自托管、愿意用 Docker 和 Linux 折腾，想减少节点手工运维的人。
- 想研究“面板 + Agent”控制面/数据面分离怎么做的开发者。
- 对 MCP 运维感兴趣，想让本地 Agent 帮忙查订单、发优惠券、看节点状态的人。
- 做内部小规模使用或技术验证，能接受当前计费/流量统计不完整的团队。

不太适合：

- 马上要对外商业售卖、依赖真实支付回调和按流量计费的场景。
- 希望开箱即用、不愿意读部署文档和排障的人。
- 需要多租户、分销、工单、复杂 BI 的规模化运营。

如果你只是想要一个“装完就能收钱”的面板，它现在还不到那个阶段；但如果你关心节点自动化接入和 MCP 这种新的运维入口，这个项目的思路值得看一看，也适合拿来改。
