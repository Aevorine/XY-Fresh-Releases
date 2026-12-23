# XY Fresh · v1.4.7

YouTube 首页按已看记录去重，X 首页控制同一作者出现频率，折叠相似长帖。支持导入设置与已看记录。可见新内容取决于平台提供的候选。

**[下载 Windows 完整安装包](https://github.com/Aevorine/XY-Fresh-Releases/releases/download/v1.4.7/xy-fresh-1.4.7-windows.zip)** · [查看全部下载](https://github.com/Aevorine/XY-Fresh-Releases/releases/tag/v1.4.7)

## 安装

推荐使用完整安装包。解压 `xy-fresh-1.4.0-windows.zip` 后双击 `Install-All.cmd`。仅装单个浏览器时，双击同目录的 `XY-Fresh.cmd` 选择浏览器。安装程序优先使用随包提供的两份压缩包，校验SHA-256和版本，写入当前用户目录，登记本机更新组件。浏览器开启时后台检查新版。若Windows不允许创建计划任务，关闭浏览器期间不会定时更新。

| 首次在浏览器确认 | 选择安装程序准备的目录 |
|---|---|
| Chrome打开 `chrome://extensions`，启用开发者模式，加载已解压的扩展程序 | `%LOCALAPPDATA%\XYFresh\chrome` |
| Edge打开 `edge://extensions`，启用开发人员模式，加载解压缩的扩展 | `%LOCALAPPDATA%\XYFresh\edge` |
| Firefox打开 `about:debugging#/runtime/this-firefox`，临时载入附加组件 | `%LOCALAPPDATA%\XYFresh\firefox\manifest.json`，重启Firefox需重新载入 |

首次加载后刷新已打开的网站。弹窗「导入导出」可导入预设、文件和分享码。旧版升级会保留当前设置，可点「一键优化」关闭旧视频回填。需要主动更新时点「数据与更新 → 下载更新」。组件使用PowerShell下载，无需IDM。仅手动解压浏览器包、没有运行安装程序的用户，请先用完整安装包注册组件，再加载上表目录。


## 本版变化

- X 浮标新增「选类别…」下拉选择器：打开任意配置话题直接进入其精选搜索，不再只能随机（随机看一个）或按顺序（换一批）轮换；下拉随弹窗话题列表变化自动更新，选中后自动复位，仍走 2.5 秒/次、10 分钟最多 6 次的防封号限速且只做正常 X 站内搜索跳转。
- 话题搜索页高亮识别更稳健：除匹配搜索词外，记录本次打开的话题与搜索词到 sessionStorage，并在 X 改写搜索 URL（空格/括号规范化）时按「话题名 + min_faves」回退匹配，保证话题条持续显示、当前话题高亮、可直接点其他话题或回首页。
- 测试：E2E 64/64；新增 AC-05i 验证 X 浮标出现类别下拉（选类别…/美女/女性花样滑冰/科技/摄影/美食/旅行），选择「女性花样滑冰」直接打开含花滑/女单/女子 + filter:media + min_faves:30 + f=top 的搜索；原有 AC-UI-1（YouTube 浮标坐标稳定）仍通过。
