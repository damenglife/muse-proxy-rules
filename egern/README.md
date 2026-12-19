# Egern 配置（Cheng Personal）

基于 Repcz/LUCY 的 Egern 配置（上游：https://github.com/Repcz/Tool/blob/X/Egern/Egern.yaml），按个人使用习惯改造。

## 导入前必改

1. `Cheng.yaml` 里 Manual 组的两个订阅链接是占位符，导入后换成自己的订阅。
2. 文件不含 MITM CA 证书，导入后在 Egern 里确认 MITM 证书状态。
3. 导入后先去 `HongKongManual` 组手动选一个香港节点（Muse 插件指向 `HongKong` 组）。
4. 不要开启从本文件 URL 自动更新，否则会覆盖本地填好的订阅链接。

## 主要改动

- 个人域名合并为一条 `or` 规则 **Cheng Personal**，出口由同名策略组控制（默认 Singapore，可切换）。
- 香港组三件套：`HongKongManual`（手动钉选）+ `HongKongSmart`（smart 自动选优），由 `HongKong` fallback 组串联，钉选节点故障时自动切 smart，恢复后切回。
- 美/新/日/台地区组为 smart 自动选优；Manual 组带信息节点过滤。
- 微信 CDN 绕隧道（bypass_tunnel_proxy，含 weixin.qq.com 上传域名）；视频流媒体去广告模块默认禁用。
- Tailscale 代理 + ts.net / 100.64.0.0/10 规则。
- DNS 沿用 LUCY：国外域名也走国内加密 DNS；Final/Microsoft/Emby 直连优先。

## 说明

这是个人配置模板，含个人域名规则与模块清单，不含订阅链接与证书。模块多为第三方去广告模块，按需启用。
