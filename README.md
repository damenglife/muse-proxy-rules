# Muse 全家桶 · Meta 分流规则

Meta 全家桶分流规则：Facebook、Instagram、Messenger、WhatsApp、Threads、Meta AI、Muse、Oculus / Meta Quest、Workplace、开发者与广告平台的流量走代理。

- 规则共 133 条（域名 110 + IP 段 23），三份文件规则一致
- 纯规则，无脚本、无 MITM，无需安装证书
- 来源：由 Loon/Egern 插件 [xxzhil/loon 的 Muse.plugin](https://github.com/xxzhil/loon)（126 条）转换并补漏；2026-12-18 核查补入 7 条 Muse / Meta AI 相关域名：`museai.com`、`ecto1.ai`、`hatch.club`、`vibes.ai`、`llamameta.net`、`meta-ohttp-config-prod.fastly-edge.com`、`meta-ohttp-relay-prod.fastly-edge.com`
- 故意未加 `stripe.com`、`arkoselabs.com` 等第三方共用域名，以免劫持其他服务的付款与验证码；注册/付款卡住时临时切全局代理即可

## 选哪个文件

| 文件 | 客户端 | 策略 |
|---|---|---|
| `Muse.sgmodule` | Shadowrocket（也兼容 Surge） | `PROXY` 写死，为 Shadowrocket 内置策略（当前选中的节点） |
| `Muse-HK.sgmodule` | Shadowrocket | 固定走模块自带的 `HK` 策略组（按节点名正则自动挑香港节点，url-test 测速选优但容差 300ms 不轻易切换（兼顾速度与出口稳定），无需预先建分组）；切其他节点不影响 Meta 流量。不要与 PROXY 版同时启用 |
| `Muse.plugin` | Loon / Egern | 安装后在插件页把 `PROXY` 选为自己的策略组 |
| `Muse.list` | Shadowrocket 等支持 RULE-SET 的客户端 | 引用时自己指定策略，可填策略组名 |
| `stash/Muse-HK.stoverride` | Stash | 固定走覆写自带的 `Muse-HK` 香港组（手动钉选，组内含自动组可选）；配合 `stash/Cheng.yaml` 主配置模板使用，见 `stash/README.md` |

## 一键导入


- Shadowrocket：[点此一键导入模块](shadowrocket://install?module=https%3A%2F%2Fraw.githubusercontent.com%2Fdamenglife%2Fmuse-proxy-rules%2Fmain%2FMuse.sgmodule)
- Shadowrocket HK 版：[点此一键导入 HK 模块](shadowrocket://install?module=https%3A%2F%2Fraw.githubusercontent.com%2Fdamenglife%2Fmuse-proxy-rules%2Fmain%2FMuse-HK.sgmodule)
- Loon：[点此一键导入插件](loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fdamenglife%2Fmuse-proxy-rules%2Fmain%2FMuse.plugin)
- Egern：[点此一键添加模块](egern:///modules/new?name=Muse%20%E5%85%A8%E5%AE%B6%E6%A1%B6&url=https%3A%2F%2Fraw.githubusercontent.com%2Fdamenglife%2Fmuse-proxy-rules%2Fmain%2FMuse.plugin)

手动导入时粘贴对应文件的直链即可，例如 Shadowrocket：配置 → 模块 → 右上角 + →
`https://raw.githubusercontent.com/damenglife/muse-proxy-rules/main/Muse.sgmodule`

raw 直链打不开时可用 jsDelivr 镜像，把直链换成
`https://cdn.jsdelivr.net/gh/damenglife/muse-proxy-rules@main/Muse.sgmodule`（其余文件同理）。

## 使用前提

- Shadowrocket 全局路由（Global Routing）选「配置 / Config」；选「代理」或「直连」时规则不参与匹配。
- Shadowrocket 模块没有 Loon 那种安装后选策略组的机制，模块版 `PROXY` 指当前选中的节点；想走指定策略组，把模块里的 `PROXY` 批量替换为组名，或改用 RULE-SET 版：

```
RULE-SET,https://raw.githubusercontent.com/damenglife/muse-proxy-rules/main/Muse.list,PROXY
```

## 姐姐专用配置 sister.conf

基于 Johnshall 的 lazy_group.conf 定制：自带地区策略组，Meta/Muse 全家桶固定走香港节点组（容差 300ms），含广告过滤；各服务规则集远程自动更新。在 Shadowrocket「配置」页右上角 + 粘贴直链导入并选中即可，不需要再装模块：
`https://raw.githubusercontent.com/damenglife/muse-proxy-rules/main/sister.conf`

## 说明

- 关键词兜底（facebook / instagram / whatsapp / oculus）和 IP 段两组范围较宽，误伤时可整组删除。IP 段为 AS32934 主要聚合段、非全量，以域名规则为主。
- 本仓库只含分流规则，不含任何节点或订阅信息。
