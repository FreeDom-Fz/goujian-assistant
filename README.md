<div align="center">

<img src="docs/images/app-icon.png" width="88" alt="购件助手">

# 购件助手 · Goujian Assistant

> *「不打开 App，也知道东西到哪了。」*

[![Platform](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#编译)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows&logoColor=white)](#编译)
[![Flutter](https://img.shields.io/badge/Flutter-3.41-02569B?style=flat-square&logo=flutter&logoColor=white)](#技术栈)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/状态-已归档-critical?style=flat-square)](#为什么停工)

**把购物平台的订单与物流放到一张表里，多账号切换，状态自动刷新。**<br>
<sub>One inbox for every parcel. Android + Windows, built with Flutter.</sub>

<img src="docs/images/promo-android.png" width="300" alt="Android 版"> <img src="docs/images/promo-windows.png" width="380" alt="Windows 版">

</div>

> ### ⚠️ 项目已归档，不再继续开发
>
> 核心方案要么逆向电商 APP 原生接口，要么用 H5 网页接口，两条路线都做不到一劳永逸。平台会持续改签名算法、改接口地址、升级风控，上线后必须长期跟进适配，一旦停下功能就直接失效。
>
> **放弃原因：**
> 1. **维护成本很高**——平台改签名/接口/鉴权时，要重新拓包、分析、逆向、改请求与解析，单次适配工作量不小。
> 2. **风控压力持续**——就算走原生接口，也存在验证码、账号风控、设备限制，需要不断跟进新增检测规则。
> 3. **合规风险高**——绕过平台校验拉取订单物流，存在侵犯平台数据保护机制与个人信息相关的法律风险，不适合长期分发。
> 4. **主动权不在自己手上**——平台一改，整个工具就瘫。
>
> 综合权衡后放弃，转向不依赖第三方接口、几乎不需要持续维护的本地工具类项目。

---

## 项目介绍

**购件助手** 是一款面向 **Android 和 Windows** 的购物物流聚合应用，基于 [文析助手 AsterLink](https://github.com/z7786/wenxi) 二次开发。

登录购物平台账号后，可以查看订单列表、跟踪物流轨迹，把常用订单和物流信息集中管理。支持多账号切换，物流状态自动刷新。

| 项目 | 说明 |
| --- | --- |
| 支持平台 | 拼多多 |
| 运行终端 | Android 7.0+ / Windows 10、11 |
| 技术栈 | Flutter 3.41 / Dart 3.11 |
| 状态 | 已归档，不再适配平台改动 |

---

## 界面

<div align="center">

<img src="docs/images/home-mobile.png" width="200" alt="手机端首页"> <img src="docs/images/android-parse.png" width="200" alt="链接解析"> <img src="docs/images/android-downloads.png" width="200" alt="下载列表"> <img src="docs/images/android-settings.png" width="200" alt="设置">

<sub>首页 ・ 链接识别 ・ 下载与订单 ・ 设置</sub>

</div>

<div align="center">

<img src="docs/images/home-windows.png" width="380" alt="Windows 端首页"> <img src="docs/images/windows-parse.png" width="380" alt="Windows 端解析">

<sub>Windows 端：同一套交互，宽屏重新排过</sub>

</div>

---

## 功能

- 应用内 WebView 登录（扫码 / 短信）
- 订单列表查看（待付款 / 待发货 / 待收货 / 待评价 / 全部）
- 物流轨迹跟踪（运输中 / 已签收 / 已入柜等状态细分）
- 多账号管理与切换
- 登录状态自动检测与刷新

---

## 技术栈

- Flutter 3.41 / Dart 3.11
- `flutter_inappwebview`（WebView 登录与页面渲染）
- `Dio`（HTTP 请求）

---

## 编译

### 环境要求

- Flutter SDK 3.41+
- Android Studio / Visual Studio（Windows 端）

### Android 构建

```bash
flutter pub get
flutter build apk --release
```

产物：`build/app/outputs/flutter-apk/app-release.apk`

### Windows 构建

```bash
flutter pub get
flutter build windows --release
```

产物：`build/windows/x64/runner/Release/`

> 改了代码想自己跑的话，先看 [docs/BUILDING.md](docs/BUILDING.md)；`config/*.example.json` 是配置模板，真实账号与密钥不入库。

---

## 为什么停工

写在这里是为了不让人抱着预期 clone 下来。逆向接口类工具的寿命不取决于代码质量，而取决于平台心情。与其维护一个随时会死的工具，不如去做不需要跟平台赛跑的东西。

---

<div align="center">

**还做过的东西**

[寻烬工具箱](https://github.com/FreeDom-Fz/xunji-toolbox-flutter) · [校园吸烟 AI 识别](https://github.com/FreeDom-Fz/Campus-Smoking-AI-Recognition-System) · [树莓派农业监测](https://github.com/FreeDom-Fz/Raspberry-dome)

<sub>周玄 · 寻烬工作室 ｜ 基于 AsterLink 二次开发 ｜ AGPL-3.0</sub>

</div>
