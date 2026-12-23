# XY Fresh · v1.4.8

YouTube 首页按已看记录去重，X 首页控制同一作者出现频率，折叠相似长帖。支持导入设置与已看记录。可见新内容取决于平台提供的候选。

**[下载 Windows 完整安装包](https://github.com/Aevorine/XY-Fresh-Releases/releases/download/v1.4.8/xy-fresh-1.4.8-windows.zip)** · [查看全部下载](https://github.com/Aevorine/XY-Fresh-Releases/releases/tag/v1.4.8)

## 安装

推荐使用完整安装包。解压 `xy-fresh-1.4.0-windows.zip` 后双击 `Install-All.cmd`。仅装单个浏览器时，双击同目录的 `XY-Fresh.cmd` 选择浏览器。安装程序优先使用随包提供的两份压缩包，校验SHA-256和版本，写入当前用户目录，登记本机更新组件。浏览器开启时后台检查新版。若Windows不允许创建计划任务，关闭浏览器期间不会定时更新。

| 首次在浏览器确认 | 选择安装程序准备的目录 |
|---|---|
| Chrome打开 `chrome://extensions`，启用开发者模式，加载已解压的扩展程序 | `%LOCALAPPDATA%\XYFresh\chrome` |
| Edge打开 `edge://extensions`，启用开发人员模式，加载解压缩的扩展 | `%LOCALAPPDATA%\XYFresh\edge` |
| Firefox打开 `about:debugging#/runtime/this-firefox`，临时载入附加组件 | `%LOCALAPPDATA%\XYFresh\firefox\manifest.json`，重启Firefox需重新载入 |

首次加载后刷新已打开的网站。弹窗「导入导出」可导入预设、文件和分享码。旧版升级会保留当前设置，可点「一键优化」关闭旧视频回填。需要主动更新时点「数据与更新 → 下载更新」。组件使用PowerShell下载，无需IDM。仅手动解压浏览器包、没有运行安装程序的用户，请先用完整安装包注册组件，再加载上表目录。


## 本版变化

- 工具栏窗口可手动调大小并记住：点击工具栏图标改为打开真正的可拖拽窗口（`chrome.windows.create` type=popup，默认 900×720，无地址栏/标签栏，不再受浏览器 action 弹窗 800×600 固定尺寸限制）。拖动边缘改变宽高、拖动标题栏移动位置，界面自动铺满任意窗口大小（<792px 流式布局、≥1200px 再放大一档、无 600px 高度上限）。
- 尺寸与位置记忆：窗口变化后 350ms 防抖保存，隐藏/关闭时再存一次，写入 `chrome.storage.local` 的 `windowBounds`（宽、高、left、top）；下次点击工具栏按记忆尺寸和位置恢复；若记忆位置超出当前屏幕，自动只重置位置保留尺寸；存储随固定扩展 ID 在自动更新后继续保留，后续无特殊要求一直沿用。
- 顶栏右上角 ⤢ 按钮保留「在新标签页全宽全高打开」，用于在当前浏览器窗口内获得更大显示；页面在标签页模式行为不变。工具栏无默认弹窗时后台 `chrome.action.onClicked` 负责打开窗口，`chrome.windows.create` 失败时回退为标签页。
- 测试：E2E 68/68；新增 AC-15a～d（清单不再有 default_popup、窗口尺寸/位置写入存储、按记忆尺寸创建且 win 模式铺满无高度上限、resize 后自动保存）。
