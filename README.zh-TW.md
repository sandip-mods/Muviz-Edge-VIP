<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**一個 Xposed 模組，在執行階段透過十一個方法掛鉤解鎖 Muviz Edge Premium，完全不修改原始 APK。**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#安裝)
[![Download](https://img.shields.io/badge/Download-v1.4-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)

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

## 安裝

1. 從 [Releases](https://github.com/sandip-mods/Muviz-Edge-VIP/releases) 取得 APK，或直接[下載 v1.4](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)。
2. 在 [Vector](https://github.com/JingMatrix/Vector) 或 LSPosed 中啟用本模組，並將 **Muviz Edge**（`com.sparkine.muvizedge`）加入作用域。
3. 強制停止 Muviz Edge 並重新開啟。

需要 Android 12 或更新版本（目標應用程式本身的要求），框架需要 root 並安裝 **Magisk 24+ 且啟用 Zygisk**。模組本身不要求任何權限。

## 相容性

| Muviz Edge | 模組 | 狀態 |
|---|---|---|
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ 正常——更新檢查器、啟動即時對話框、動畫按鈕 |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ 正常——新增頁尾移除 |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ 正常——啟動圖示、底部 Toast |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ 正常——無圖示、置中 Toast |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ 已淘汰——樁返回型別缺陷 |

在 Android 13 模擬器（x86_64）、Vector 2.2 (3120) 與 Play 商店版 Muviz Edge 上測試。Muviz Edge 在大多數更新中會重新命名內部類別——當模組找不到目標時，會停用對應功能並記錄日誌，而不是憑猜測行事。

## 運作原理

該模組是一個普通的 `IXposedHookLoadPackage` 實作。在 `handleLoadPackage` 中，它過濾 `com.sparkine.muvizedge` 的主程序，然後安裝：

- **4 個 `XC_MethodReplacement` 常數返回掛鉤**——進階狀態（`lh.c(String)` → `true`）、獎勵廣告載入器（`lu1.a(Context, hs0)` → `void`）、插頁廣告載入器（`zs0.a(Context)` → `void`）、PairIP 授權檢查（`LicenseClient.checkLicense` → `void`）；
- **1 個遠端設定翻轉**——在讀取伺服器下發的值之前，將 `show_widgets_banner` 旗標（`je0.a(String)`）強制為 `false`，因此宣傳橫幅轉接器項目永遠不會被建立；
- **1 個轉接器裁剪**——AOD 設計格線的 `getItemCount`（`wx1.a()`）回傳 `size + 1` 而不是 `size + 2`，因此頁尾項目（檢視類型 2，`screen_list_footer`）永遠不會被綁定；
- **3 個檢視掛鉤**——`SettingsFragment.w(...)` 與 `ProFragment.H(...)` 的 *after* 掛鉤用於隱藏列並注入署名，`HomeActivity.onCreate` 的 *after* 掛鉤負責歡迎 Toast；
- **1 個更新檢查掛鉤**（1.4 新增）——`HomeActivity.onCreate` 的 *after*：每次啟動都會取得 `Update.json`，當存在更大的 `versionCode` 時顯示更新對話框。

模組只**引用** Xposed API——真實實作由框架（Vector 的 legacy bridge 或 LSPosed）在執行階段提供。這對 Vector 是硬性要求：如果 API 類別被編譯進模組的 dex，模組會被拒絕載入，提示 *"The Xposed API classes are compiled into the module's APK"*。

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
