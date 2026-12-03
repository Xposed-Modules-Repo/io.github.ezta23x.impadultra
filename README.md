# I'm Pad Ultra

![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)
![Android API](https://img.shields.io/badge/API-27%2B-brightgreen.svg)
![Mode](https://img.shields.io/badge/Mode-Zygisk%20%7C%20LSPosed-orange.svg)

让 Android 手机以平板协同端身份登录目标应用，实现两台手机同时在线与消息同步，同时保留手机原生界面排版与硬件设备信息。

> Enable Pad / tablet co-login on Android phones for QQ, WeChat, TIM, WeCom, DingTalk, Xiaohongshu, and Pinduoduo while keeping native phone UI and device identity.
> Source & Docs: [ezta23x/I-Am-Pad-Ultra](https://github.com/ezta23x/I-Am-Pad-Ultra) · [English README](https://github.com/ezta23x/I-Am-Pad-Ultra/blob/master/README_EN.md)

---

## 运行模式与下载

本仓库同步发布以下两种产物，亦可前往 [主仓库 Releases](https://github.com/ezta23x/I-Am-Pad-Ultra/releases) 获取：

| 模式 | 产物 | 运行环境 | 说明 |
| :--- | :--- | :--- | :--- |
| **Zygisk 模式** | `impad.ultra-zygisk-*.zip` | KernelSU / Magisk Zygisk | 免框架独立运行，主流机型下 QQ / TIM 零驻留且无框架注入痕迹，未勾选应用零占用 |
| **LSPosed 模式** | `impad.ultra-*-release.apk` | Root + LSPosed / LSPatch | 适合已部署 LSPosed 环境的用户；主流机型下 QQ / TIM 同样零 Hook，但框架自身注入痕迹无法消除，仍可能触发风控 |

> **切勿双开**：两种模式均可单独运行全部支持应用；**同一应用请勿同时在 Zygisk WebUI 与 LSPosed 中启用**。

---

## 支持应用与适配基线

| 应用 | 包名 | 适配验证版本 | 说明 |
| :--- | :--- | :--- | :--- |
| **QQ** | `com.tencent.mobileqq` | `9.3.90` | 全品牌手机平板协同登录，保留原生机型信息 |
| **TIM** | `com.tencent.tim` | `4.1.0` | 全品牌手机平板协同登录 |
| **微信** | `com.tencent.mm` | `8.0.80` | 作为平板同时登录，保留手机端 UI 与后台保活 |
| **企业微信** | `com.tencent.wework` | `5.0.13` | 开启平板端多设备同时在线 |
| **钉钉** | `com.alibaba.android.rimet` | `9.0.10` | 开启多端同时登录 |
| **小红书** | `com.xingin.xhs` | `9.54.1` | 开启平板端多设备登录 |
| **拼多多** | `com.xunmeng.pinduoduo` | `8.34.0` | 主进程平板登录，保持手机端商品流排版 |
| **政企定制端** | `com.airchina.wecompro` / `com.zwfw.YueZhengYi` / `com.cscec.portal` / `cn.powerchina.pact` | — | 国航之翼、粤政易、中建门户、中电建平板协同登录 |

---

## 安装与注意事项

- **LSPosed 模式**：安装 APK 后在 LSPosed 管理器中启用本模块，勾选目标应用，强行停止目标应用后重开即可。
- **Zygisk 模式**：下载 `impad.ultra-zygisk-*.zip`，在 KernelSU 搭配 ZygiskNext 或 ReZygisk，或在已开启 Zygisk 的 Magisk 中刷入并重启，通过 WebUI 按需勾选应用保存即可。
- **环境隐藏与风控**：若目标应用存在 Root 或环境检测，请配合 Shamiko、Zygisk Assistant、HMA 等常规隐藏方案使用；如在 LSPosed 下使用 QQ / TIM 遇风控下线，建议取消 LSPosed 勾选并改用 Zygisk 模式。
- **多品牌兼容性**：当前主要基于小米真机实测，其余品牌按宿主判定逻辑适配；OPPO / 一加 / 真我等机型需挂钩厂商接口无法零驻留，如遇未生效或掉线欢迎附日志反馈。
- **问题反馈**：请携带机型、系统版本、运行模式、目标应用版本及日志前往主仓库 [提交 Issue](https://github.com/ezta23x/I-Am-Pad-Ultra/issues/new/choose)。
