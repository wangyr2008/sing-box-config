# sing-box-config

个人 sing-box 配置备份（sing-box 1.12+ 格式）。

## 文件

| 文件 | 说明 |
| --- | --- |
| `config.json` | 主配置，放置于 `/etc/sing-box/config.json` |
| `rules/fakeipfilter-googlecn.json` | 自定义 fakeipfilter 规则集（22 个域名）：Google 系在国内有 CDN 节点但连通性不稳的域名，需真实 IP 就近解析，不走 FakeIP |

## 配置要点

- **DNS**：国内域名与 `⚡️ Direct` 出站走 `local`（系统解析器，`prefer_go: true`），境外域名走 Google DoH（经代理），FakeIP 段 `198.19.0.0/16`，开启 `optimistic` 与 `reverse_mapping`。`ali` DoH 仍作为 `route.default_domain_resolver` 使用。自定义的 `fakeipfilter-googlecn` 前置并强制走 FakeIP，使其绕过 `geosite-cn` 的国内分支、交由 `route` 规则按域名分流；`fakeipfilter-!cn` 走 Google DoH 取真实 IP。
- **分流**：`geosite` / `geoip` 规则集来自 SagerNet 与 MetaCubeX，经 `gh-proxy.com` 加速拉取，按需分派到 `⚡️ Direct`、`🌐 Proxy`、`✨ AIGC`、`🍿 GlobalMedia` 及各地域 `urltest` 出站。
- **入站**：TUN（`172.19.0.1/30`，`auto_route` + `auto_redirect`）与 mixed 代理（`0.0.0.0:7890`）。
- **API**：监听 `0.0.0.0:9090`，内置 dashboard。

## 使用

```bash
# 校验配置
sing-box check -c /etc/sing-box/config.json

# 启动
sing-box run -c /etc/sing-box/config.json
```

## 注意

- `✈️ 我的节点`、各 `urltest` 出站的 `outbounds` 均为空，需自行填入真实节点。
- API `secret` 为默认弱口令，部署到公网前请替换。
- 本仓库公开，仅含配置结构，不含任何真实节点凭据。
