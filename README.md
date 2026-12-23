# XY Fresh · v1.4.6

YouTube 首页按已看记录去重，X 首页控制同一作者出现频率，折叠相似长帖。支持导入设置与已看记录。可见新内容取决于平台提供的候选。

**[下载 Windows 完整安装包](https://github.com/Aevorine/XY-Fresh-Releases/releases/download/v1.4.6/xy-fresh-1.4.6-windows.zip)** · [查看全部下载](https://github.com/Aevorine/XY-Fresh-Releases/releases/tag/v1.4.6)

## 安装

推荐使用完整安装包。解压 `xy-fresh-1.4.0-windows.zip` 后双击 `Install-All.cmd`。仅装单个浏览器时，双击同目录的 `XY-Fresh.cmd` 选择浏览器。安装程序优先使用随包提供的两份压缩包，校验SHA-256和版本，写入当前用户目录，登记本机更新组件。浏览器开启时后台检查新版。若Windows不允许创建计划任务，关闭浏览器期间不会定时更新。

| 首次在浏览器确认 | 选择安装程序准备的目录 |
|---|---|
| Chrome打开 `chrome://extensions`，启用开发者模式，加载已解压的扩展程序 | `%LOCALAPPDATA%\XYFresh\chrome` |
| Edge打开 `edge://extensions`，启用开发人员模式，加载解压缩的扩展 | `%LOCALAPPDATA%\XYFresh\edge` |
| Firefox打开 `about:debugging#/runtime/this-firefox`，临时载入附加组件 | `%LOCALAPPDATA%\XYFresh\firefox\manifest.json`，重启Firefox需重新载入 |

首次加载后刷新已打开的网站。弹窗「导入导出」可导入预设、文件和分享码。旧版升级会保留当前设置，可点「一键优化」关闭旧视频回填。需要主动更新时点「数据与更新 → 下载更新」。组件使用PowerShell下载，无需IDM。仅手动解压浏览器包、没有运行安装程序的用户，请先用完整安装包注册组件，再加载上表目录。


## 本版变化

- X 六个默认话题全部启用精选搜索式，修复换到「摄影」等话题时内容差：每个话题限定正向相关词、只保留含图片/视频的帖子（`filter:media`，科技除外）、设置最低点赞数，并排除回复、纯链接、纯转帖；美女/摄影额外排除 AI 生成绘画。
  - 美女：写真/摄影/穿搭/时尚/古风/妆容 + `filter:media min_faves:100`
  - 女性花样滑冰：花滑/女单/女子/女选手/冰舞 + `filter:media min_faves:30`
  - 科技：科技/人工智能/数码/芯片/机器人 + `min_faves:100`
  - 摄影：作品/实拍/相机/胶片/风光/人像 + `filter:media min_faves:50`
  - 美食：探店/做法/食谱/烘焙/家常菜 + `filter:media min_faves:50`
  - 旅行：攻略/风景/打卡/自驾/人文 + `filter:media min_faves:50`
- 仍按热门（Top）排序、仅在手动操作时限速跳转（2.5 秒 1 次、10 分钟 6 次），不调用 X API、不自动点赞关注；弹窗可在每行写「显示名 | X搜索词」自行收紧或放宽。
- 测试：AC-05g 校验六个内置搜索式（含摄影、女性花样滑冰的媒体与点赞门槛），AC-X15a/c 更新为新媒体/点赞阈值；Chromium e2e 63/63。
