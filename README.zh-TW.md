<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**一個 Xposed 模組，在執行階段透過十一個方法掛鉤解鎖 Muviz Edge Premium，完全不修改原始 APK。**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#安裝)
[![Download](https://img.shields.io/badge/Download-v1.5-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.5/MuvizEdgeVIP_v1.5.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="畫面底部的歡迎提示">
<img src="docs/images/premium-credit.png" width="200" alt="Premium 頁顯示 Unlimited Access 與署名">
<img src="docs/images/settings-credit.png" width="200" alt="設定頁顯示署名，隱藏了多餘列">
<img src="docs/images/aod-footer-gone.png" width="200" alt="AOD 格線以最後一張設計卡片結尾，無頁尾">

</div>

## 功能特色

- **全部進階內容解鎖：** 所有視覺化套件（線條、波浪、光效、粒子）、色彩自由與 AOD 自由均視為已購買——無需購買，無需解鎖流程。
- **無廣告：** 獎勵廣告與插頁廣告載入器在源頭被停用，鎖定套件的流程與過渡頁永遠不會載入或顯示廣告。
- **無 Play 授權檢查：** PairIP 授權檢查被中和——不會當機，也不會出現到期提示。
- **清爽的 AOD 格線：** "New AOD designs are in the works / Follow us / Connect with Us" 頁尾項目永遠不會被建立，AOD 格線與設定頁中的小工具宣傳橫幅也被移除——格線直接以最後一張設計卡片結尾。
- **清爽的設定頁：** 隱藏「檢查更新」與「聯絡支援」列（及其分隔線），頁尾擴展為全寬。
- **品牌標識：** 在 Premium 頁的 *You have Unlimited Access* 下方與設定頁頁尾顯示 "Moded By Sandip Mod's" 署名；啟動約 0.5 秒後，一個帶模組圖示的白色歡迎提示以真正的系統 **Toast 出現在標準的底部置中位置**，450 毫秒滑入，約 3 秒後自動消失。
- **自動更新：** 每次啟動應用程式時，模組都會檢查本儲存庫中的 `Update.json`，若有更新的建置，會在啟動時立即顯示 YouTube 風格的**有可用更新**對話框——帶有柔和的淡入/縮放動畫以及按下時會彈動的膠囊按鈕。*更新*會開啟發佈頁面；*稍後*僅在本次工作階段中關閉（只要更新仍待安裝，下次啟動會再次顯示）。離線時保持靜默。
- **不重新打包：** 掛鉤在程序啟動時安裝。目標應用程式保留原始簽章、資料與 Play 商店更新。

每個掛鉤獨立載入：如果未來應用程式更新改變了某個目標，該功能會記錄失敗，其餘功能繼續正常運作。

完整技術細節——掛鉤表、smali 對照說明、建置流程：[MODULE.md](MODULE.md)（英語）。

## Install

1. Install the Vector or LSPosed module zip, and reboot.
2. Download `MuvizEdgeVIP_v1.5.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases) and install it like a normal app.
   - Coming from the old package `com.sandipmods.muvizedge` (v1.3 or earlier)? Uninstall it first — the package name changed.
3. Open the Vector/LSPosed **Manager → Modules → Muviz Edge VIP**:
   - Toggle the module **on**;
   - In the scope, check **Muviz Edge** (`com.sparkine.muvizedge`).
4. Force-stop Muviz Edge (or reboot) and open it. Done.

## 相容性

| Muviz Edge | 模組 | 狀態 |
|---|---|---|
| 2.1.6.0 (145) | 1.5 (build 6) | ✅ 正常——更新檢查器、啟動即時對話框、動畫按鈕 |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ 正常——新增頁尾移除 |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ 正常——啟動圖示、底部 Toast |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ 正常——無圖示、置中 Toast |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ 已淘汰——樁返回型別缺陷 |

在 Android 13 模擬器（x86_64）、Vector 2.2 (3120) 與 Play 商店版 Muviz Edge 上測試。Muviz Edge 在大多數更新中會重新命名內部類別——當模組找不到目標時，會停用對應功能並記錄日誌，而不是憑猜測行事。

## 運作原理

此模組使用現代 **libxposed API 102**（`io.github.libxposed.api`，Vector 2.2+ / LSPosed API ≥ 102）。`onPackageReady` 只處理 `com.sparkine.muvizedge` 的主程序，其他程序立即分離，並透過反射與 `hook(member).intercept(...)` 安裝十個攔截器：

- **4 個常數回傳攔截器**——進階狀態（`lh.c(String)` → `true`）、獎勵廣告載入器（`lu1.a(Context, hs0)` → `null`）、插頁廣告載入器（`zs0.a(Context)` → `null`）、PairIP 授權檢查（`LicenseClient.checkLicense` → `null`）；
- **1 個遠端設定翻轉**——在讀取伺服器值之前，將 `show_widgets_banner` 旗標（`je0.a(String)`）強制為 `false`，因此推廣橫幅適配器項目永遠不會被建立；
- **1 個適配器裁剪**——AOD 網格的 `getItemCount`（`wx1.a()`）回傳 `size + 1` 而非 `size + 2`，因此頁尾項目（檢視類型 2，`screen_list_footer`）永遠不會被綁定；
- **3 個檢視攔截器**——`AodFragment.H(...)`、`SettingsFragment.w(...)` 與 `ProFragment.H(...)` 在原始版面膨脹後隱藏橫幅與列並注入署名；
- **1 個主活動攔截器**——`HomeActivity.onCreate` 同時執行歡迎 Toast 與更新檢查（1.4 新增）。

`module.prop` 啟用 `exceptionMode=protective` 與 `autoHotReload=true`；在管理員中更新模組會就地替換所有舊鉤子。僅供編譯的 API 類別永遠不會被打包進 APK 的 dex。

[架構與完整掛鉤表](MODULE.md#how-it-works) · [建置流程](MODULE.md#build)（均為英語）

## 已知限制

- **版本鎖定目標：** 掛鉤引用混淆後的名稱（`lh.c`、`lu1.a`、`zs0.a`、`wx1.a`、`je0.a`）。Muviz Edge 更新重新命名它們後，受影響的功能會被停用（每個失敗都單獨記錄）——應用程式本身絕不會當機。
- **新版 Android 上的歡迎 Toast：** 未來 Android 版本可能透過框架 Toast 政策限制檢視 Toast；這只影響歡迎提示——僅外觀問題，其餘功能不受影響。
- **僅英語：** Toast 與署名字串為英語。
- 目前僅在模擬器上測試；在實體手機上需要先安裝 Magisk + Zygisk + Vector/LSPosed。

## 疑難排解

| 問題 | 嘗試 |
|---|---|
| 框架日誌中沒有 `[MuvizEdgeVIP]` 行 | 模組未載入：確認它在 Vector/LSPosed 管理器中已啟用且 Muviz Edge 在作用域內，然後強制停止應用程式。 |
| 管理器日誌顯示 *"Cannot load module … Xposed API classes compiled into the APK"* | 你使用的不是官方 Release APK——重新建置，確保 API 樁不進入 dex。 |
| 模組已載入但某個功能缺失 | 在日誌中查找該功能的 `… hook ok` 行；失敗的掛鉤會記錄堆疊，其他掛鉤仍然生效。 |
| 模組已載入，應用程式看起來沒有變化 | 掛鉤在程序啟動時附加：強制停止 Muviz Edge（不要只是切到背景）或重新啟動裝置。 |

框架日誌位置（Vector）：`/data/adb/lspd/log/modules_*.log`。

## 銘謝與授權

使用 [Vector](https://github.com/JingMatrix/Vector)（JingMatrix）作為掛鉤框架，[apktool](https://apktool.org) 與 [jadx](https://github.com/skylot/jadx) 用於分析，以及 [libxposed](https://github.com/libxposed/api) API 介面。

Muviz Edge 版權歸其開發者（Sparkine）所有。本專案與該開發者沒有任何關聯或認可。僅供**個人與教育用途**——此處不重新散佈任何 Play 商店 APK；模組只包含掛鉤。
