# RuiCraftNova · 锐创 Nova 更新通道

锐创 Nova（Android · Minecraft Java 版启动器）的更新清单仓库。客户端不依赖本仓库源码，只读取根目录的 [`update.json`](update.json)。

## 客户端怎么用

- 每次冷启动启动器（以及设置页点「检查更新」）都会请求 `update.json`，请求带时间戳参数绕开 CDN 缓存，所以**发版后第一次检查就能看到新版本**。
- 版本比较：先比 `versionCode`，相等再按版本名逐段比数字（`2.9.13` → `[2, 9, 13]`）。
- 发现新版本 → 弹出更新弹窗（更新说明 / 立即更新 / 稍后再说）→ 下载 APK → 校验 SHA-256 → 拉起系统安装器。
- 读取地址（按顺序回退）：
  1. `https://raw.githubusercontent.com/321566dogcube/RuiCraftNova/main/update.json`
  2. jsDelivr：`https://cdn.jsdelivr.net/gh/321566dogcube/RuiCraftNova@main/update.json`（及 fastly / gcore 节点）
  3. `https://gh-proxy.com/https://raw.githubusercontent.com/321566dogcube/RuiCraftNova/main/update.json`

## 发版流程（每次更新完立即执行）

1. 构建新的 debug APK，计算 `sha256` 与 `sizeBytes`，上传到 CDN 得到直链 `apkUrl`。
2. 用新版本内容覆盖本仓库根目录的 `update.json`（版本号 + 更新说明 + APK 直链 + 校验值）。

## update.json 字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `versionName` | string | 版本名，如 `2.9.13` |
| `versionCode` | int | 版本号（必须大于旧版） |
| `publishedAt` | string | 发布日期 `YYYY-MM-DD` |
| `notes` | string[] | 更新说明，一条一行 |
| `apkUrl` | string | 安装包直链 |
| `sha256` | string | 安装包 SHA-256（小写十六进制） |
| `sizeBytes` | long | 安装包字节数 |
| `force` | bool | `true` = 强制更新（不显示「稍后再说」） |
| `mirrorUrls` | string[] | 可选，备用下载地址 |
