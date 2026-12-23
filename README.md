# XY Fresh · Releases

> 只放发布产物与简介，源码不在此仓库。

**XY Fresh** 是适用于 Chrome、Edge、Firefox 的浏览器扩展：让 YouTube 每次显示没看过的新内容，让 X 不再同质化，支持配置一键导入。

## 下载哪个
| 浏览器 | 文件 |
|---|---|
| Chrome / Edge | `xy-fresh-1.1.0-chromium.zip` |
| Firefox | `xy-fresh-1.1.0-firefox.zip` |
| 机器可读版本信息 | `update.json` |

## 安装（三步）
1. 解压对应 zip 到固定文件夹（里面能看到 `manifest.json`）。
2. Chrome 打开 `chrome://extensions`，Edge 打开 `edge://extensions`，开启开发者/开发人员模式，「加载已解压的扩展程序」选择该文件夹。
3. Firefox 打开 `about:debugging#/runtime/this-firefox`，「临时载入附加组件」选择文件夹里的 `manifest.json`（永久安装需 AMO 签名）。

## 功能
- **YouTube**：隐藏之前看过的、已观看/看到一半的、Shorts 货架；每次进入首页轮换主题；注入按上传时间排序的「新鲜内容」探索专区；新内容不足自动补充。
- **X**：自动切到「正在关注」时间线；隐藏看过的推文；作者配额与冷却窗；隐藏转帖、推广、回复；新内容不足自动加载更多。
- **一键导入导出**：三个预设（均衡推荐 / 只看新内容 / 极简）、文件一键导入、分享码（`XYF1:` 开头）一键导入，可同时合并已看记录。
- **隐私**：零遥测、无第三方请求、只保存内容 ID 不存标题；权限只有 `storage` 与两个站点。
- **性能**：同步决策 p95 远低于 100ms（200 条实测约 0.3ms）。

## 更新日志
## XY Fresh v1.1.0

自动更新与升级。

### 自动更新（Chrome / Edge / Firefox）
- 扩展后台每6小时自动检查新版（读取发布仓库的 `update.json`，只读、无账号），发现新版本时在工具栏图标显示「新」角标，弹窗顶部出现更新提示与对应安装包下载按钮
- 弹窗「数据」页签新增「自动更新与升级」卡片：当前版本、最新版本、最近检查时间、状态，以及「立即检查更新」按钮
- 扩展每分钟检查一次磁盘上的 `manifest.json`：一旦自动更新器把新文件写到磁盘，扩展自动重启切换到新版本，无需手动刷新或重启浏览器
- 权限新增 `alarms`（定时检查用）与只读主机权限 `raw.githubusercontent.com`（读取更新信息）
- 后台接口版本 API 3 → 4

### Windows 自动更新器（无人值守）
- `xy-fresh-updater.ps1`：从公开 Release 信息读取最新版本 → 按已安装目录选择 Chromium 版或 Firefox 版 → 下载 zip → 校验 SHA-256 → 校验包内 `manifest.json` 版本与关键文件 → 备份当前版本（每个浏览器只留最近1份）→ 替换文件 → 失败自动回滚
- `install-updater-windows.ps1`：注册当前用户计划任务 `XYFresh-AutoUpdate`（登录时 + 每4小时，无需管理员权限）；可指定 Chrome / Edge / Firefox 安装目录，支持 `-Uninstall`
- `install-windows.ps1` 解压后默认自动注册更新器（可用 `-NoAutoUpdate` 跳过）
- 新版本发布时自动把 `update.json` 同步到发布仓库主分支，扩展与更新器始终读到最新版本信息


## 版本策略
每个仓库只保留最近 2 个 Release，更早的版本会被自动删除。
