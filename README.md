# PSOBB 简体中文游戏资源

本仓库为《Phantasy Star Online Blue Burst》的「本地化管理」（Localization Manager）插件提供简体中文游戏资源。译文和术语由 PSO Localization 项目维护。

[在 Gitee 查看](https://gitee.com/k1reek/psobb-zh-resources) · [在 GitHub 查看](https://github.com/warmonipa/psobb-zh-resources)

## 如何更新

使用支持在线更新的插件包，打开「本地化管理」。

- **首次切换**时，选择「自定义 · 中文」并确认切换。
- **已经在用中文**时，打开「详情」，点击「刷新中文资源」。
- 按插件提示重启游戏，让更新后的资源完全生效。如果提示已是最新，无需重启。

插件只在上述两种操作时检查中文版本。启动游戏或打开窗口不会触发下载。网络不可用时，仍可使用已验证的本地资源。无需登录代码托管平台，也无需将仓库文件手动复制到游戏目录。

## 文件清单

| 文件 | 用途 |
| --- | --- |
| `unitxt_cs.prs` | 游戏主文本 |
| `unitxt_shop_cs.prs` | 商店文本 |
| `unitxt_ws_cs.prs` | WS 文本 |
| `texturechineses.xvm` | 中文界面纹理 |
| `title_cs.prs` | 标题画面 |
| `ccconsole_cs.xvm` | 角色创建界面文字纹理 |
| `manifest.bin` | 资源版本、六个文件的大小与 SHA-256 摘要，以及发布签名 |

## 版本与校验

Gitee 和 GitHub 使用相同的 `zh-版本号` 标签。插件同时检查两站的清单，优先使用当前网络下先返回有效新版本的站点，只下载有变化的文件。下载失败时会尝试另一站的同一版本。

插件使用内置公钥验证清单签名，再核对每个文件的大小和摘要。校验失败的文件不会安装。游戏启动器、英文和日文资源均不在本仓库更新范围内。

## 反馈与署名

如遇错字或更新失败，请在任一站点的 Issues 中提供资源版本、出现位置和具体提示。请勿附上账号信息或完整日志。

本项目由玩家维护，与 SEGA 无隶属关系。资源来源及使用说明见 [NOTICE.txt](NOTICE.txt) 和 [LICENSE](LICENSE)。
