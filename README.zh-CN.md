<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**一个 Xposed 模块，在运行时通过十一个方法钩子解锁 Muviz Edge Premium，完全不修改原始 APK。**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#安装)
[![Download](https://img.shields.io/badge/Download-v1.5-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.5/MuvizEdgeVIP_v1.5.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="屏幕底部的欢迎提示">
<img src="docs/images/premium-credit.png" width="200" alt="Premium 页显示 Unlimited Access 与署名">
<img src="docs/images/settings-credit.png" width="200" alt="设置页显示署名，隐藏了多余行">
<img src="docs/images/aod-footer-gone.png" width="200" alt="AOD 网格以最后一张设计卡片结尾，无页脚">

</div>

## 功能特性

- **全部高级内容解锁：** 所有可视化包（线条、波浪、光效、粒子）、颜色自由和 AOD 自由均视为已购买——无需购买，无需解锁流程。
- **无广告：** 激励广告和插页广告加载器在源头被禁用，锁定包的流程和过渡页永远不会加载或显示广告。
- **无 Play 许可检查：** PairIP 许可检查被中和——不会崩溃，也不会出现过期提示。
- **清爽的 AOD 网格：** "New AOD designs are in the works / Follow us / Connect with Us" 页脚项永远不会被创建，AOD 网格和设置页中的小组件推广横幅也被移除——网格直接以最后一张设计卡片结尾。
- **清爽的设置页：** 隐藏"检查更新"和"联系支持"行（及其分隔线），页脚扩展为全宽。
- **品牌标识：** 在 Premium 页的 *You have Unlimited Access* 下方和设置页页脚显示 "Moded By Sandip Mod's" 署名；启动约 0.5 秒后，一个带模块图标的白色欢迎提示作为真正的系统 **Toast 出现在标准的底部居中位置**，450 毫秒滑入，约 3 秒后自动消失。
- **自动更新：** 每次启动应用时，模块都会检查本仓库中的 `Update.json`，若有更新的构建，会在启动时立即显示 YouTube 风格的**有可用更新**对话框——带有柔和的淡入/缩放动画以及按下时会弹动的胶囊按钮。*更新*会打开发布页面；*稍后*仅在本次会话中关闭（只要更新仍待安装，下次启动会再次显示）。离线时保持静默。
- **不重新打包：** 钩子在进程启动时安装。目标应用保留原始签名、数据和 Play 商店更新。

每个钩子独立加载：如果未来应用更新改变了某个目标，该功能会记录失败，其余功能继续正常工作。

完整技术细节——钩子表、smali 对照说明、构建流程：[MODULE.md](MODULE.md)（英语）。

## Install

1. Install the Vector or LSPosed module zip, and reboot.
2. Download `MuvizEdgeVIP_v1.5.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases) and install it like a normal app.
   - Coming from the old package `com.sandipmods.muvizedge` (v1.3 or earlier)? Uninstall it first — the package name changed.
3. Open the Vector/LSPosed **Manager → Modules → Muviz Edge VIP**:
   - Toggle the module **on**;
   - In the scope, check **Muviz Edge** (`com.sparkine.muvizedge`).
4. Force-stop Muviz Edge (or reboot) and open it. Done.

## 兼容性

| Muviz Edge | 模块 | 状态 |
|---|---|---|
| 2.1.6.0 (145) | 1.5 (build 6) | ✅ 正常——更新检查器、启动即时对话框、动画按钮 |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ 正常——新增页脚移除 |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ 正常——启动图标、底部 Toast |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ 正常——无图标、居中 Toast |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ 已废弃——桩返回类型缺陷 |

在 Android 13 模拟器（x86_64）、Vector 2.2 (3120) 和 Play 商店版 Muviz Edge 上测试。Muviz Edge 在大多数更新中会重命名内部类——当模块找不到目标时，会关闭对应功能并记录日志，而不是凭猜测行事。

## 工作原理

该模块使用现代 **libxposed API 102**（`io.github.libxposed.api`，Vector 2.2+ / LSPosed API ≥ 102）。`onPackageReady` 只处理 `com.sparkine.muvizedge` 的主进程，其他进程立即分离，并通过反射和 `hook(member).intercept(...)` 安装十个拦截器：

- **4 个常量返回拦截器**——高级状态（`lh.c(String)` → `true`）、激励广告加载器（`lu1.a(Context, hs0)` → `null`）、插页广告加载器（`zs0.a(Context)` → `null`）、PairIP 许可检查（`LicenseClient.checkLicense` → `null`）；
- **1 个远程配置翻转**——在读取服务器值之前，将 `show_widgets_banner` 标志（`je0.a(String)`）强制为 `false`，因此推广横幅适配器项永远不会被创建；
- **1 个适配器裁剪**——AOD 网格的 `getItemCount`（`wx1.a()`）返回 `size + 1` 而不是 `size + 2`，因此页脚项（视图类型 2，`screen_list_footer`）永远不会被绑定；
- **3 个视图拦截器**——`AodFragment.H(...)`、`SettingsFragment.w(...)` 和 `ProFragment.H(...)` 在原始布局膨胀后隐藏横幅与行并注入署名；
- **1 个主活动拦截器**——`HomeActivity.onCreate` 同时执行欢迎 Toast 和更新检查（1.4 新增）。

`module.prop` 启用 `exceptionMode=protective` 和 `autoHotReload=true`；在管理器中更新模块会就地替换所有旧钩子。仅用于编译的 API 类永远不会被打包进 APK 的 dex。

[架构与完整钩子表](MODULE.md#how-it-works) · [构建流程](MODULE.md#build)（均为英语）

## 已知限制

- **版本锁定目标：** 钩子引用混淆后的名称（`lh.c`、`lu1.a`、`zs0.a`、`wx1.a`、`je0.a`）。Muviz Edge 更新重命名它们后，受影响的功能会被禁用（每个失败都单独记录）——应用本身绝不会崩溃。
- **新版 Android 上的欢迎 Toast：** 未来 Android 版本可能通过框架 Toast 策略限制视图 Toast；这只影响欢迎提示——仅外观问题，其余功能不受影响。
- **仅英语：** Toast 和署名字符串为英语。
- 目前仅在模拟器上测试；在实体手机上需要先安装 Magisk + Zygisk + Vector/LSPosed。

## 故障排除

| 问题 | 尝试 |
|---|---|
| 框架日志中没有 `[MuvizEdgeVIP]` 行 | 模块未加载：检查它在 Vector/LSPosed 管理器中已启用且 Muviz Edge 在作用域内，然后强制停止应用。 |
| 管理器日志显示 *"Cannot load module … Xposed API classes compiled into the APK"* | 你使用的不是官方 Release APK——重新构建，确保 API 桩不进入 dex。 |
| 模块已加载但某个功能缺失 | 在日志中查找该功能的 `… hook ok` 行；失败的钩子会记录堆栈，其他钩子仍然生效。 |
| 模块已加载，应用看起来没有变化 | 钩子在进程启动时附加：强制停止 Muviz Edge（不要只是切到后台）或重启设备。 |

框架日志位置（Vector）：`/data/adb/lspd/log/modules_*.log`。

## 鸣谢与许可

使用 [Vector](https://github.com/JingMatrix/Vector)（JingMatrix）作为钩子框架，[apktool](https://apktool.org) 和 [jadx](https://github.com/skylot/jadx) 用于分析，以及 [libxposed](https://github.com/libxposed/api) API 接口。

Muviz Edge 版权归其开发者（Sparkine）所有。本项目与该开发者没有任何关联或认可。仅供**个人和教育用途**——此处不重新分发任何 Play 商店 APK；模块只包含钩子。
