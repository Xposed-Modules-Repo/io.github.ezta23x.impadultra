[主仓库（简体中文）](https://github.com/ezta23x/I-Am-Pad-Ultra/blob/master/README.md) | [English README](https://github.com/ezta23x/I-Am-Pad-Ultra/blob/master/README_EN.md)

# I'm Pad Ultra

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://github.com/ezta23x/I-Am-Pad-Ultra/blob/master/LICENSE)
[![Android API](https://img.shields.io/badge/API-27%2B-brightgreen.svg)](https://developer.android.com/about/versions/oreo/android-8.1)
[![Mode](https://img.shields.io/badge/Mode-Zygisk%20%7C%20LSPosed-orange.svg)](https://github.com/ezta23x/I-Am-Pad-Ultra/releases/latest)
[![Main Repo](https://img.shields.io/badge/GitHub-ezta23x%2FI--Am--Pad--Ultra-181717.svg)](https://github.com/ezta23x/I-Am-Pad-Ultra)

让 Android 手机以平板协同端身份登录目标应用，实现两台手机同时在线与消息同步，同时保留手机原生界面排版与硬件设备信息。

> Enable Pad / tablet co-login on Android phones for QQ, WeChat, TIM, WeCom, DingTalk, Xiaohongshu, and Pinduoduo while keeping native phone UI and device identity. Full docs & source: [ezta23x/I-Am-Pad-Ultra](https://github.com/ezta23x/I-Am-Pad-Ultra).

---

## 运行模式与下载

本仓库同步提供 **LSPosed**（`impad.ultra-*-release.apk`，含 `arm64-v8a` / `armeabi-v7a` / `x86` / `x86_64` 四架构）与 **Zygisk**（`impad.ultra-zygisk-*.zip`）两种产物，也可前往 [主仓库 Releases](https://github.com/ezta23x/I-Am-Pad-Ultra/releases/latest) 下载：

| 模式 | 产物 | 运行环境 | 说明 |
| :--- | :--- | :--- | :--- |
| **Zygisk 模式** | `impad.ultra-zygisk-*.zip` | KernelSU（ZygiskNext / ReZygisk）或 Magisk Zygisk | 免框架独立运行，主流机型下 QQ / TIM 零驻留且无框架注入痕迹，未勾选应用零占用 |
| **LSPosed 模式** | `impad.ultra-*-release.apk` | Root + LSPosed / LSPatch | 适合已部署 LSPosed 环境的用户；框架自身注入痕迹无法消除，用于 QQ / TIM 仍可能因风控触发下线 |

> **切勿双开**：两种模式均可单独运行全部支持应用；**同一应用请勿同时在 Zygisk WebUI 与 LSPosed 中启用**。

---

## 支持应用与适配基线

| 应用 | 包名 | 适配验证版本 | 说明 |
| :--- | :--- | :--- | :--- |
| **QQ** | `com.tencent.mobileqq` | `9.3.90` | 全品牌手机平板协同登录（不改 `Build.MODEL` 与 `Pandora`） |
| **TIM** | `com.tencent.tim` | `4.1.0` | 全品牌手机平板协同登录 |
| **微信** | `com.tencent.mm` | `8.0.80` | 作为平板同时登录，保留手机端 UI 与 `:push` 后台保活 |
| **企业微信** | `com.tencent.wework` | `5.0.13` | 开启平板端多设备同时在线 |
| **钉钉** | `com.alibaba.android.rimet` | `9.0.10` | 开启多端同时登录 |
| **小红书** | `com.xingin.xhs` | `9.54.1` | 开启平板端多设备登录 |
| **拼多多** | `com.xunmeng.pinduoduo` | `8.34.0` | 主进程平板登录，保持手机端商品流排版 |
| **政企定制端** | `com.airchina.wecompro` / `com.zwfw.YueZhengYi` / `com.cscec.portal` / `cn.powerchina.pact` | — | 国航之翼、粤政易、中建门户、中电建平板协同登录 |

---

## 安装与注意事项

- **LSPosed 模式**：安装 APK 后在 LSPosed 管理器中启用本模块，勾选需要开启平板登录的目标应用，强行停止目标应用后重开即可。
- **Zygisk 模式**：从 Releases 下载 `impad.ultra-zygisk-*.zip` 在 KernelSU / Magisk 中刷入并重启，通过 WebUI 按需勾选应用保存即可。
- **QQ / TIM 与环境隐藏**：若目标应用有常规 Root / 环境检测，请配合日常隐藏方案（如 Shamiko、Zygisk Assistant、HMA 等）；如在 LSPosed 下使用 QQ / TIM 仍遇风控下线，建议取消 LSPosed 勾选并改用 Zygisk 模式。
- **问题反馈**：请携带机型、系统版本、运行模式、目标应用版本及日志前往主仓库 [提交 Issue](https://github.com/ezta23x/I-Am-Pad-Ultra/issues/new/choose)。
