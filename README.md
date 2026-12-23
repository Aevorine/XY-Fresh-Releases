# XY Fresh · v1.4.5

YouTube 首页按已看记录去重，X 首页控制同一作者出现频率，折叠相似长帖。支持导入设置与已看记录。可见新内容取决于平台提供的候选。

**[下载 Windows 完整安装包](https://github.com/Aevorine/XY-Fresh-Releases/releases/download/v1.4.5/xy-fresh-1.4.5-windows.zip)** · [查看全部下载](https://github.com/Aevorine/XY-Fresh-Releases/releases/tag/v1.4.5)

## 安装

推荐使用完整安装包。解压 `xy-fresh-1.4.0-windows.zip` 后双击 `Install-All.cmd`。仅装单个浏览器时，双击同目录的 `XY-Fresh.cmd` 选择浏览器。安装程序优先使用随包提供的两份压缩包，校验SHA-256和版本，写入当前用户目录，登记本机更新组件。浏览器开启时后台检查新版。若Windows不允许创建计划任务，关闭浏览器期间不会定时更新。

| 首次在浏览器确认 | 选择安装程序准备的目录 |
|---|---|
| Chrome打开 `chrome://extensions`，启用开发者模式，加载已解压的扩展程序 | `%LOCALAPPDATA%\XYFresh\chrome` |
| Edge打开 `edge://extensions`，启用开发人员模式，加载解压缩的扩展 | `%LOCALAPPDATA%\XYFresh\edge` |
| Firefox打开 `about:debugging#/runtime/this-firefox`，临时载入附加组件 | `%LOCALAPPDATA%\XYFresh\firefox\manifest.json`，重启Firefox需重新载入 |

首次加载后刷新已打开的网站。弹窗「导入导出」可导入预设、文件和分享码。旧版升级会保留当前设置，可点「一键优化」关闭旧视频回填。需要主动更新时点「数据与更新 → 下载更新」。组件使用PowerShell下载，无需IDM。仅手动解压浏览器包、没有运行安装程序的用户，请先用完整安装包注册组件，再加载上表目录。


## 本版变化

- 修复 X 话题搜索内容质量差：默认话题不再直接搜原始宽泛词，而是内置精选 X 搜索式并按热门（Top）排序——「美女」限定写真/摄影/插画/穿搭/模特等正向词，`min_faves:50` 过滤低互动；「女性花样滑冰」映射为花滑/女单/女子/女选手/冰舞等常用说法，`min_faves:10`；两者都排除回复、纯链接、纯转帖（`-filter:replies -filter:links -filter:retweets`），显著减少营销号、机器人、无关内容。
- 其他自定义话题默认附加「非回复、非纯链接、非纯转帖」过滤；弹窗话题框改为每行一个，支持「显示名 | X搜索词」覆盖任意话题的搜索式（上限放宽到 160 字），保存后话题条显示显示名、悬停提示实际搜索词。
- 仍只在手动操作时做 X 正常站内搜索跳转，限速 2.5 秒/次、10 分钟最多 6 次，不调用 X API、不自动点赞关注发帖；话题搜索页话题条高亮、同标签轮换、回首页不变。
- 测试：AC-05g、AC-X15a～d 改为校验精选搜索式；新增 AC-X15e 自定义「显示名 | 搜索词」；Chromium e2e 63/63。
