# I'm Pad Ultra

让手机端实现主流应用平板多端协同登录的 LSPosed 模块（同时在主仓库提供免框架的 Zygisk 模式）。在保留 11 款主流应用平板登录能力的基础上，重点重构了 QQ 防掉线、零常驻扫描与缓存隐蔽性。

## 核心特性

- **QQ `:MSF` 进程隔离与零常驻扫描**：仅作用于 `com.tencent.mobileqq:MSF` 进程，不篡改 `Build.MODEL` 与系统平板属性；命中缓存时不加载 `libdexkit.so`，未命中时扫描后立即释放 `DexKitBridge`。
- **低痕迹缓存与残留清理**：将校验缓存迁移至 `code_cache/.oat_profile_meta`，启动时自动清理历史 `shared_prefs` 与旧目录残留。
- **Tinker 热补丁与多进程时序修复**：完善微信 / 企业微信热补丁加载时序，过滤沙盒进程，限制微信与拼多多仅主进程注入。
- **双模式可选**：本商店提供 LSPosed 模块 APK；如需 Magisk / KernelSU 免框架运行，可前往主仓库 Releases 获取 `impad-zygisk.zip`。

## 支持应用（共 11 款）

微信、QQ、TIM、企业微信、钉钉、小红书、拼多多、国航之翼、粤政易、中建、中电建。

## 使用说明与注意事项

1. 安装本模块并在 LSPosed 中启用，仅勾选需要平板登录的宿主应用。
2. **请勿与同类平板模式模块（如 impad pro、I-Am-Pad 等）同时对同一宿主启用**，避免重复 Hook 引发冲突。
3. 以 QQ 为例，首次启用或宿主更新后建议：在 HMA 中对目标应用隐藏本模块 -> 冷启动一次 QQ 至登录页生成缓存 -> 彻底结束 QQ 进程后重新打开扫码登录。

## 项目主页与反馈

- 源码与 Zygisk 版本：https://github.com/ezta23x/I-Am-Pad-Ultra
- 开源协议：GPL-3.0
