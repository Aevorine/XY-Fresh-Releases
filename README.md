# XY Fresh · v1.4.1

YouTube 首页按已看记录去重，X 首页控制同一作者出现频率，折叠相似长帖。支持导入设置与已看记录。可见新内容取决于平台提供的候选。

**[下载 Windows 完整安装包](https://github.com/Aevorine/XY-Fresh-Releases/releases/download/v1.4.1/xy-fresh-1.4.1-windows.zip)** · [查看全部下载](https://github.com/Aevorine/XY-Fresh-Releases/releases/tag/v1.4.1)

## 安装

推荐使用完整安装包。解压 `xy-fresh-1.4.0-windows.zip` 后双击 `Install-All.cmd`。仅装单个浏览器时，双击同目录的 `XY-Fresh.cmd` 选择浏览器。安装程序优先使用随包提供的两份压缩包，校验SHA-256和版本，写入当前用户目录，登记本机更新组件。浏览器开启时后台检查新版。若Windows不允许创建计划任务，关闭浏览器期间不会定时更新。

| 首次在浏览器确认 | 选择安装程序准备的目录 |
|---|---|
| Chrome打开 `chrome://extensions`，启用开发者模式，加载已解压的扩展程序 | `%LOCALAPPDATA%\XYFresh\chrome` |
| Edge打开 `edge://extensions`，启用开发人员模式，加载解压缩的扩展 | `%LOCALAPPDATA%\XYFresh\edge` |
| Firefox打开 `about:debugging#/runtime/this-firefox`，临时载入附加组件 | `%LOCALAPPDATA%\XYFresh\firefox\manifest.json`，重启Firefox需重新载入 |

首次加载后刷新已打开的网站。弹窗「导入导出」可导入预设、文件和分享码。旧版升级会保留当前设置，可点「一键优化」关闭旧视频回填。需要主动更新时点「数据与更新 → 下载更新」。组件使用PowerShell下载，无需IDM。仅手动解压浏览器包、没有运行安装程序的用户，请先用完整安装包注册组件，再加载上表目录。


## 本版变化

- 修复弹窗过窄：新版 Chrome 会把弹窗里的 `max-width:100vw` 算成弹窗自身宽度，导致弹窗缩到约 300px、统计卡片标题和说明被截成「YouT…」「隐藏…」。现在弹窗固定为 792px 宽（Chrome 弹窗 800px 上限内可用最大宽度，约为原先窄弹窗宽度的 2.7 倍），不再用视口单位参与弹窗尺寸计算。
- 界面整体放大：基础字号 13→15px、标题 15→17px、数字 20→24px，按钮、卡片内边距、开关与标签点击区域同步放大；窗口与字号叠加后可视内容约是原来窄弹窗的 3 倍。宽屏标签页（≥1000px）仍自动铺满，窄标签页（<792px）由脚本切换为流式铺满。
- 顶栏新增「在标签页中打开」按钮（四角展开图标，悬停提示+aria-label），需要更大显示时可整页打开。
- 统计卡片标题与说明改为自动换行、不再省略号截断，三个卡片等高对齐；「隐藏 … · 新内容 … · p95 …ms」在弹窗里完整可读。
- 测试：新增 AC-14a（792px 下三格统计与说明完整、无截断、无横向溢出、字号 ≥15px、有展开按钮）与 AC-14b（390px 窄标签页无横向溢出），真实弹窗窗口宽度经 Chrome 扩展弹窗实测。
