ChunkSpoke 1.10.7-rc1（内部测试版 / Internal RC / 非正式发布）
================================================================

这是内部测试版本，仅用于 Task #206-#209（六步学习链 / 进度与掌握状态 /
复习流程）在真实 Android 手机上的验收，不是正式版，也未推送给所有用户。
正式更新源（version.json / docs/version.json / assets/version.json）未改动，
本目录不参与 App 内置 OTA 检查，只能手动下载安装。

与正式版 1.10.6 的唯一差异：versionName 1.10.7-rc1 + versionCode 各 ABI +1
（armeabi-v7a 3107 / arm64-v8a 4107 / x86_64 6107）。
业务代码（libapp.so）与 Task #208 最终 APK 逐字节一致，数据库结构未变
（SQLite v4），可覆盖安装并保留学习记录。

三 ABI 包：
  ChunkSpoke-1.10.7-rc1-arm64-v8a.apk    versionCode 4107  （绝大多数真机选这个）
  ChunkSpoke-1.10.7-rc1-armeabi-v7a.apk  versionCode 3107  （老 32 位 ARM 设备）
  ChunkSpoke-1.10.7-rc1-x86_64.apk       versionCode 6107  （模拟器/极少设备）

包名：com.chunkspoke.app    签名证书 SHA-256：
  3244b4f8af39a4fca1b6dbef5fdac8bacf7e0b8cf88cae33094b2428ece77465（与正式一致）

覆盖升级要求：手机当前装的是正式包 com.chunkspoke.app 且 versionCode < 4107
（即 <= 1.10.6）。若当前装的是 1.10.6 的 x86_64/32 位包请对应选择。
不要卸载旧应用再安装，否则会丢失学习记录。

下载地址（2026-12-30 实测可用，均 HTTP 200，下载后 SHA-256 与本目录 sha256.txt 一致）：
  [线路 1 · GitHub Pages，与正式版下载同源域名]
  https://dukekang0124.github.io/chunkspoke-releases/rc/1.10.7-rc1/ChunkSpoke-1.10.7-rc1-arm64-v8a.apk
  https://dukekang0124.github.io/chunkspoke-releases/rc/1.10.7-rc1/ChunkSpoke-1.10.7-rc1-armeabi-v7a.apk
  https://dukekang0124.github.io/chunkspoke-releases/rc/1.10.7-rc1/ChunkSpoke-1.10.7-rc1-x86_64.apk
  https://dukekang0124.github.io/chunkspoke-releases/rc/1.10.7-rc1/sha256.txt
  （Pages 在推送后约 10 分钟才生效；本目录 2026-12-30 首次检查时曾为 404，复检已 200。）
  [线路 2 · raw.githubusercontent.com 备用]
  https://raw.githubusercontent.com/Dukekang0124/chunkspoke-releases/main/rc/1.10.7-rc1/ChunkSpoke-1.10.7-rc1-arm64-v8a.apk
  https://raw.githubusercontent.com/Dukekang0124/chunkspoke-releases/main/rc/1.10.7-rc1/ChunkSpoke-1.10.7-rc1-armeabi-v7a.apk
  https://raw.githubusercontent.com/Dukekang0124/chunkspoke-releases/main/rc/1.10.7-rc1/ChunkSpoke-1.10.7-rc1-x86_64.apk
  https://raw.githubusercontent.com/Dukekang0124/chunkspoke-releases/main/rc/1.10.7-rc1/sha256.txt
  （同文件也可用 github.com/Dukekang0124/chunkspoke-releases/raw/main/rc/1.10.7-rc1/... 访问）

校验（本目录 sha256.txt）：
  c851aa7f1485db393aaaffedebb5208630b5fde9d15f9998e888ba9396349dc3  ChunkSpoke-1.10.7-rc1-armeabi-v7a.apk
  754f610bb5d93c08b04593bc566c17d3a21fce302731e68bd5797f830f4bbf70  ChunkSpoke-1.10.7-rc1-arm64-v8a.apk
  429c4f7d3b797ce5e8ea3ea1e2d63c290aaf7a80adb241f6ed61795571dbcccd  ChunkSpoke-1.10.7-rc1-x86_64.apk

本文件所在目录同时提供 version.json（RC 元数据，仅供记录，未接入正式更新源）。
