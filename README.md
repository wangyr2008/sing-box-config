# sing-box-config

个人 sing-box 配置备份（sing-box 1.12+ 格式）。

## 文件

| 文件 | 说明 |
| --- | --- |
| `config.json` | 主配置，放置于 `/etc/sing-box/config.json` |

## 配置要点

- **DNS**：阿里 DoH / 腾讯 DoH 解析国内域名，Google DoH 走代理解析境外域名，FakeIP 段 `198.19.0.0/16`，开启 `optimistic` 与 `reverse_mapping`。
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
- 本仓库为私有备份，请勿公开分发。
