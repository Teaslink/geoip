# Teaslink/geoip

本仓库镜像 [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) 的 `release` 分支。每天 08:30（Asia/Shanghai，UTC 00:30）比对两边的提交；提交相同则不推送、不刷新 CDN。文件路径和目录布局与上游 `release` 一致。

This repo mirrors the `release` branch of [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip). A job at 08:30 Asia/Shanghai (00:30 UTC) compares the two commits and skips the push and the CDN purge when they already match. Paths and layout stay the same as upstream.

## 下载 / URLs

路径与上游相同，只把仓库名换成 `Teaslink/geoip`。

- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/Country.mmdb
- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/Country-without-asn.mmdb
- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/GeoLite2-ASN.mmdb
- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/geoip.dat
- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/surge/cn.txt
- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/srs/cn.srs
- https://cdn.jsdelivr.net/gh/Teaslink/geoip@release/mrs/cn.mrs
- https://raw.githubusercontent.com/Teaslink/geoip/release/geoip.dat

`release` 上还有 `clash/`、`text/`、`dat/`、`nginx/`（allow 与 deny）以及 GeoLite2 原件。

## 许可与署名 / License

发布文件来自 Loyalsoldier/geoip，许可为 [CC-BY-SA-4.0](LICENSE)。

This product includes GeoLite2 data created by MaxMind, available from <https://www.maxmind.com>.

瘦身前的完整源码（另含 GPL-3.0）在标签 `pre-slim-2026-12-05`。

## 回滚 / Rollback

标签 `pre-slim-2026-12-05` 指向瘦身前的 `master`：`1ce52ca63fc1061faca343eb41e5f7208fced093`。

```bash
git fetch origin tag pre-slim-2026-12-05
git checkout pre-slim-2026-12-05
```

要让 `master` 回到该标签，请另开分支或 PR。`release` 分支不随这个标签变化。
