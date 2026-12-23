# XY Fresh · Releases

> 只放发布产物与简介，源码不在此仓库。

**XY Fresh** 是适用于 Chrome、Edge、Firefox 的浏览器扩展：让 YouTube 每次显示没看过的新内容，让 X 不再同质化，支持配置一键导入。

## 下载哪个
| 浏览器 | 文件 |
|---|---|
| Chrome / Edge | `xy-fresh-1.3.1-chromium.zip` |
| Firefox | `xy-fresh-1.3.1-firefox.zip` |
| 机器可读版本信息 | `update.json` |

## 安装（三步）
1. 解压对应 zip 到固定文件夹（里面能看到 `manifest.json`）。
2. Chrome 打开 `chrome://extensions`，Edge 打开 `edge://extensions`，开启开发者/开发人员模式，「加载已解压的扩展程序」选择该文件夹。
3. Firefox 打开 `about:debugging#/runtime/this-firefox`，「临时载入附加组件」选择文件夹里的 `manifest.json`（永久安装需 AMO 签名）。
4. Windows 一键安装：双击 `XY-Fresh.cmd`（图形控制台：选浏览器 → 一键安装）；之后更新全自动。

## 功能
- **YouTube**：只在首页过滤并保底12条可见；每次打开/刷新自动切到不同类别；卡片「不喜欢」一键永久屏蔽（或 Alt+Shift+D）；隐藏看过的、已观看、Shorts；注入「新鲜内容」探索专区；快捷键 Alt+Shift+R 换一批 / Alt+Shift+H 显示已隐藏。
- **X**：自动切到「正在关注」时间线；隐藏看过的推文；作者配额与冷却窗；隐藏转帖、推广、回复；「换换口味」话题条（美女、女性花样滑冰等，可自定义）；新内容不足自动加载更多。
- **一键导入导出**：三个预设（均衡推荐 / 只看新内容 / 极简）、文件一键导入、分享码（`XYF1:` 开头）一键导入，可同时合并已看记录。
- **全自动更新**：统一控制台 `XY-Fresh.ps1`（图形界面选浏览器 → 一键安装/更新/修复/查看/卸载）；扩展发现新版后通过本机更新组件自动下载、校验、替换并自重启，无需手动操作。
- **隐私**：零遥测、无第三方请求、只保存内容 ID 不存标题；权限为 `storage`、`alarms`、`nativeMessaging` 与两个站点及只读更新地址。
- **性能**：同步决策 p95 远低于 100ms（200 条实测约 0.3ms）。

## 更新日志
## XY Fresh v1.3.1

- 修复：浏览器安装包 zip 里之前只有扩展文件，解压后找不到 `XY-Fresh.cmd` / `XY-Fresh.ps1`（控制台脚本是 Release 页的另外两个独立资产），按指南「解压后目录里有脚本」操作会扑空。现在 Chromium 与 Firefox 两个 zip 根目录都直接附带 `XY-Fresh.cmd`、`XY-Fresh.ps1`、`INSTALL.md`：下载一个 zip → 解压 → 双击 `XY-Fresh.cmd` 即可打开控制台一键安装/更新，或按 INSTALL.md 手动加载扩展。
- 提示：不要直接双击 `XY-Fresh.ps1`（Windows 默认会用记事本打开 .ps1），请双击 `XY-Fresh.cmd`。


## 版本策略
每个仓库只保留最近 2 个 Release，更早的版本会被自动删除。
