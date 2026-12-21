# Stash 配置（Cheng 个人版）

个人 Stash 主配置 + Muse 钉香港覆写。骨架参考 Repcz 的 Stash.yaml，分组与取舍镜像 `egern/Cheng.yaml`。

## 文件

| 文件 | 用途 |
|---|---|
| `Cheng.yaml` | 主配置模板：三机场 proxy-providers、地区 select + 隐藏 url-test（容差 300ms，含韩国与 Others 兜底组）、Microsoft/Emby/Final 直连优先、GitHub 走新加坡、微信 CDN 直连 |
| `Muse-HK.stoverride` | Muse 全家桶覆写：133 条规则（引用仓库根目录 `Muse.list`）走自带 `Muse-HK` 香港组 |
| `Tailscale.stoverride` | 尾网节点覆写：type: tailscale、accept-inbound 开、显式 ts.net / 100.64.0.0/10 规则钉尾网（自动路由真机实测没压过 Lan/Final 直连），交互登录不填 auth-key |
| `Cheng-订阅.stoverride` | 订阅链接覆写（带参数表单）：在 App 里填三个机场订阅，链接只存本机；配合 URL 导入的 Cheng.yaml 使用，免下载改文件 |

## 导入顺序

1. 导入 `Cheng.yaml`（可直接用 URL 导入：`https://raw.githubusercontent.com/damenglife/muse-proxy-rules/main/stash/Cheng.yaml`），再安装 `Cheng-订阅.stoverride` 覆写，在参数表单里填三个机场的真实订阅链接并启用；链接只保存在本机。也可以下载 Cheng.yaml 把占位链接改成本地文件导入，二选一。
2. 在「覆写」里从 URL 下载并启用 Muse-HK 覆写：
   `https://raw.githubusercontent.com/damenglife/muse-proxy-rules/main/stash/Muse-HK.stoverride`
3. 进 `Muse-HK` 组确认里面有香港节点，手动选一个钉住（默认停在组内 `Muse-HK-Auto` 自动组）。组筛空会被 Stash 当 DIRECT 直连，务必确认非空。

## 注意

- 不要把 `Muse-HK` 改成 Stash 5.1 的 smart 组：smart 按连接选路、出口 IP 会变。
- 本目录不含任何真实订阅、节点或密钥；`Cheng.yaml` 含个人域名清单（Cheng Personal 组）。
- 尚未真机实测：导入后先验 Muse-HK 组非空、微信发图、地区组节点齐全（尤其美国组含纽约节点）。
