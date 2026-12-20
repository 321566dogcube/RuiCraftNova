# RuiCraftNova · 锐创 Nova 更新通道

锐创 Nova（Android · Minecraft Java 版启动器）的更新清单仓库。客户端不依赖本仓库源码，只读取根目录的 [`update.json`](update.json)。

## 客户端怎么用

每次冷启动启动器（以及设置页点「检查更新」）都会同时跑两条通道，整轮最长 8 秒：

1. **静态源并发竞速**：raw.githubusercontent（直连）/ jsDelivr（cdn / fastly / gcore）/ gh-proxy 同时请求，谁先返回合法清单用谁，其余立即取消；单源超时 7 秒。
2. **新鲜通道（保证「刚发布立刻能检测到」）**：`https://github.com/321566dogcube/RuiCraftNova/commits/main.atom`（`cache-control: max-age=0, must-revalidate`，不缓存）取 main 最新提交 SHA → 再请求 `https://raw.githubusercontent.com/321566dogcube/RuiCraftNova/<sha>/update.json`。按 SHA 锁定的 raw 是全新缓存路径，必定回源。

为什么需要两条通道：实测 raw.githubusercontent 给 update.json 套了 `max-age=300` 强缓存、jsDelivr 更久，query 时间戳和 `Cache-Control: no-cache` 都绕不开——发版后的几分钟里普通地址拿到的还是旧清单（旧清单里的 APK 链接/校验值可能对应被替换掉的构建）。新鲜通道不受影响；静态源先返回时，客户端最多再等 2.5 秒让新鲜通道给出更高或同版本的结果，**版本号相同时以新鲜通道为准**。

- 版本比较：先比 `versionCode`，相等再按版本名逐段比数字（`2.9.13` → `[2, 9, 13]`）。
- 新版本发布后每次冷启动都会重新检查（没有 12 小时节流）；同一版本点过「稍后再说」12 小时内不再弹。
- 发现新版本 → 弹出更新弹窗（更新说明 / 立即更新 / 稍后再说）→ 下载 APK → 校验 SHA-256 → 拉起系统安装器；缺「安装未知应用」权限会引导去系统设置，返回后自动继续。

## 发版流程（每次更新完立即执行）

1. 构建新的 debug APK，计算 `sha256` 与 `sizeBytes`，上传到 CDN 得到直链 `apkUrl`，下载回验 sha256 一致。
2. 用新版本内容覆盖本仓库根目录的 `update.json`（版本号 + 更新说明 + APK 直链 + 校验值）。覆盖后无需其他操作，客户端下次检查立刻可见。
3. （可选）刷新 jsDelivr：`GET https://purge.jsdelivr.net/gh/321566dogcube/RuiCraftNova@main/update.json`。即使不刷新，新鲜通道也会让新版本立刻可检测。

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
