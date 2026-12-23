# XY Fresh · v1.4.3

YouTube 首页按已看记录去重，X 首页控制同一作者出现频率，折叠相似长帖。支持导入设置与已看记录。可见新内容取决于平台提供的候选。

**[下载 Windows 完整安装包](https://github.com/Aevorine/XY-Fresh-Releases/releases/download/v1.4.3/xy-fresh-1.4.3-windows.zip)** · [查看全部下载](https://github.com/Aevorine/XY-Fresh-Releases/releases/tag/v1.4.3)

## 安装

推荐使用完整安装包。解压 `xy-fresh-1.4.0-windows.zip` 后双击 `Install-All.cmd`。仅装单个浏览器时，双击同目录的 `XY-Fresh.cmd` 选择浏览器。安装程序优先使用随包提供的两份压缩包，校验SHA-256和版本，写入当前用户目录，登记本机更新组件。浏览器开启时后台检查新版。若Windows不允许创建计划任务，关闭浏览器期间不会定时更新。

| 首次在浏览器确认 | 选择安装程序准备的目录 |
|---|---|
| Chrome打开 `chrome://extensions`，启用开发者模式，加载已解压的扩展程序 | `%LOCALAPPDATA%\XYFresh\chrome` |
| Edge打开 `edge://extensions`，启用开发人员模式，加载解压缩的扩展 | `%LOCALAPPDATA%\XYFresh\edge` |
| Firefox打开 `about:debugging#/runtime/this-firefox`，临时载入附加组件 | `%LOCALAPPDATA%\XYFresh\firefox\manifest.json`，重启Firefox需重新载入 |

首次加载后刷新已打开的网站。弹窗「导入导出」可导入预设、文件和分享码。旧版升级会保留当前设置，可点「一键优化」关闭旧视频回填。需要主动更新时点「数据与更新 → 下载更新」。组件使用PowerShell下载，无需IDM。仅手动解压浏览器包、没有运行安装程序的用户，请先用完整安装包注册组件，再加载上表目录。


## 本版变化

- 取消「独立大窗口」：顶栏展开按钮改为在当前浏览器窗口内新开全宽全高的标签页，不再另开独立窗口；弹窗本体保持 Chrome 允许的最大 800×600（内容 792px、基础字号 18px）。
- 宽屏再放大一档：标签页宽度 ≥1200px 时整套界面字号与间距再次放大（基础 20px、标题 23px、统计数字 34px、按钮 48px），内容铺满整窗宽度，长宽度都显著增加。
- 测试：AC-14d 改为校验点击展开按钮在同一浏览器上下文新开标签页（宽 1280、body=1280、无横向溢出、宽屏字号 ≥20px）。
