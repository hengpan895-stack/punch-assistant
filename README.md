# 工位打卡助手 · 下载站

公开下载页：<https://dl.gwzs1.cn/>

本仓库同时是 Cloudflare Pages 的发布源，`main` 分支提交后会自动部署。

## 当前版本

- 版本：v3.20
- versionCode：33
- 安装包：`PunchAssistant-v3.20.apk`
- SHA-256：`9776C0A4F2699133170B583027CF8A744C6FCD4F95BF9AA868CB68B2873C69BE`

## 文件说明

- `index.html`：下载页
- `version.json`：App 更新检查用的版本清单（versionCode、APK、SHA-256、更新说明）
- `PunchAssistant-v3.20.apk`：当前 Android 安装包
- `_headers`：Cloudflare Pages 安全响应头
- `404.html`：缺失文件 404 页面
- `PRIVACY.md`：隐私说明
- `CHANGELOG.md`：更新记录

## 发布流程

1. 构建新版 APK，并确认版本签名与旧版一致；
2. 把新版 APK、更新后的 `version.json`、`index.html` 放入仓库根目录；
3. 删除上一版 APK，保留当前版本；
4. 提交并推送到 `main`；
5. 等待 Cloudflare Pages 自动部署，检查 `version.json` 与 APK 的 SHA-256。

## 安全注意事项

- 不要提交 `keystore/`、签名密码、AccessKey 或 API Token；
- 建议保持 GitHub、Cloudflare、阿里云账号开启 MFA；
- 更新包安装由 Android 系统校验签名；网站发布权限需要妥善保护。
