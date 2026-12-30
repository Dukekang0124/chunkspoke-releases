ChunkSpoke 1.10.7-rc1（内部测试版 / Internal RC / 非正式发布）
================================================================

这是内部测试版本，仅用于 Task #206-#209（六步学习链 / 进度与掌握状态 /
复习流程）在真实 Android 手机上的验收，不是正式版，也未推送给所有用户。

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
（即 ≤ 1.10.6）。若当前装的是 1.10.6 的 x86_64/32 位包请对应选择。
不要卸载旧应用再安装，否则会丢失学习记录。

本文件所在目录同时提供 version.json（RC 元数据，仅供记录，未接入正式更新源）。
