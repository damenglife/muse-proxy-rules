# Stash 配置（Cheng 个人版）

个人 Stash 主配置 + Muse 钉香港覆写。骨架参考 Repcz 的 Stash.yaml，分组与取舍镜像 `egern/Cheng.yaml`。

## 文件

| 文件 | 用途 |
|---|---|
| `Cheng.yaml` | 主配置模板：三机场 proxy-providers、地区 select + 隐藏 url-test（容差 300ms，含韩国与 Others 兜底组）、Microsoft/Emby/Final 直连优先、GitHub 走新加坡、微信 CDN 直连 |
| `Muse-HK.stoverride` | Muse 全家桶覆写：133 条规则（引用仓库根目录 `Muse.list`）走自带 `Muse-HK` 香港组 |

## 导入顺序

1. 导入 `Cheng.yaml`，把三个占位订阅链接（`your-flybit-subscription` 等）换成自己的 Clash/Mihomo/Stash 格式订阅；不用的机场整段删掉。不要开启从本文件 URL 自动更新，否则会覆盖填好的订阅链接。
2. 在「覆写」里从 URL 下载并启用 Muse-HK 覆写：
   `https://raw.githubusercontent.com/damenglife/muse-proxy-rules/main/stash/Muse-HK.stoverride`
3. 进 `Muse-HK` 组确认里面有香港节点，手动选一个钉住（默认停在组内 `Muse-HK-Auto` 自动组）。组筛空会被 Stash 当 DIRECT 直连，务必确认非空。

## 注意

- 不要把 `Muse-HK` 改成 Stash 5.1 的 smart 组：smart 按连接选路、出口 IP 会变。
- 本目录不含任何真实订阅、节点或密钥；`Cheng.yaml` 含个人域名清单（Cheng Personal 组）。
- 尚未真机实测：导入后先验 Muse-HK 组非空、微信发图、地区组节点齐全（尤其美国组含纽约节点）。
