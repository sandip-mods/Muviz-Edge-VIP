<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**An Xposed module that unlocks Muviz Edge Premium, with every change made at runtime by eleven method hooks and the original APK left untouched.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#install)
[![Framework](https://img.shields.io/badge/Vector%20%7C%20LSPosed-required-5B3DF5?style=for-the-badge)](#install)
[![Download](https://img.shields.io/badge/Download-v1.5-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.5/MuvizEdgeVIP_v1.5.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="Welcome toast at the bottom of the screen">
<img src="docs/images/premium-credit.png" width="200" alt="Premium tab with Unlimited Access and credit">
<img src="docs/images/settings-credit.png" width="200" alt="Settings page with credit and hidden rows">
<img src="docs/images/aod-footer-gone.png" width="200" alt="AOD grid ending at the last design card, no footer">

</div>

## Features

- **Every premium pack unlocked:** all visualizer packs (lines, waves, lights, particles), color freedom and AOD freedom behave as purchased — no purchases, no unlock flow.
- **Ad-free:** rewarded and interstitial ad loaders are disabled at the source, so locked-pack flows and transitions never load or show an ad.
- **No Play license check:** the PairIP licensing check is neutralised — no crash, no expiry prompt.
- **Clean AOD grid:** the "New AOD designs are in the works / Follow us / Connect with Us" footer item is never created, and the widgets promo banner is removed from both the AOD grid and Settings — the grid simply ends at the last design card.
- **Clean Settings:** "Check for Update" and "Contact Support" rows (and their separators) are hidden, and the footer is widened to full width.
- **Branding done right:** a "Moded By Sandip Mod's" credit appears under *You have Unlimited Access* in the Premium tab and in the Settings footer, and a white welcome pill with the module icon shows as a real system **Toast at the standard bottom-center position** ~0.5 s after launch, sliding in over 450 ms and auto-dismissing after ~3 s.
- **Self-updating:** on every app launch the module checks `Update.json` in this repo and, when a newer build is out, shows a YouTube-style **Update available** dialog right at launch — with a soft fade/scale-in and pill buttons that animate on press. *Update* opens the release page, *Later* dismisses it for that session (it returns on the next launch while the update is pending). Silent when offline.
- **Nothing repacked:** hooks are installed at process start. The target app keeps its original signature, its data, and its Play Store updates.

Every hook loads independently: if one target changes in a future app update, that feature logs a failure and the rest keep working.

Full technical details — hook table, smali-parity notes, build pipeline: [MODULE.md](MODULE.md).

## Install

1. Install the Vector or LSPosed module zip, and reboot.
2. Download `MuvizEdgeVIP_v1.5.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases) and install it like a normal app.
   - Coming from the old package `com.sandipmods.muvizedge` (v1.3 or earlier)? Uninstall it first — the package name changed.
3. Open the Vector/LSPosed **Manager → Modules → Muviz Edge VIP**:
   - Toggle the module **on**;
   - In the scope, check **Muviz Edge** (`com.sparkine.muvizedge`).
4. Force-stop Muviz Edge (or reboot) and open it. Done.

## Compatibility

| Muviz Edge | Module | Status |
|---|---|---|
| 2.1.6.0 (145) | 1.5 (build 6) | ✅ Working — libxposed API 102, hot reload |
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ Working — update checker added |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Working — footer removal added |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Working — launcher icon, bottom toast |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Working — no icon, centered toast |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Superseded — stub return-type bug |

Tested on a physical phone and an Android 13 emulator (x86_64) with Vector 2.2 (3120) and the Play-Store build of Muviz Edge. Muviz Edge renames its internal classes between updates — when a target disappears, that feature is logged as failed and turned off rather than guessed at.

## How it works

The module uses the modern **libxposed API 102** (`io.github.libxposed.api`, Vector 2.2+ / LSPosed API ≥ 102). It extends `XposedModule`; `onPackageReady` filters for the main process of `com.sparkine.muvizedge`, detaches everywhere else, and installs ten interceptors through reflection and `hook(member).intercept(chain -> ...)`:

- **4 constant-return interceptors** — premium state (`lh.c(String)` → `true`), rewarded-ad loader (`lu1.a(Context, hs0)` → `null`), interstitial-ad loader (`zs0.a(Context)` → `null`), PairIP license check (`LicenseClient.checkLicense` → `null`);
- **1 remote-config flip** — the `show_widgets_banner` flag (`je0.a(String)`) is forced to `false` before the server-sent value is read, so the promo banner adapter item is never created;
- **1 adapter trim** — the AOD designs grid's `getItemCount` (`wx1.a()`) returns `size + 1` instead of `size + 2`, so the footer item (view type 2, `screen_list_footer`) is never bound;
- **3 view interceptors** — `AodFragment.H(...)`, `SettingsFragment.w(...)` and `ProFragment.H(...)` sweep the banner and inject/hide views after the original layout is inflated;
- **1 home-activity interceptor** — `HomeActivity.onCreate` runs the welcome **Toast** and the `Update.json` check (new in 1.4) together; "Later" dismisses the dialog only for the session.

`module.prop` enables `exceptionMode=protective` and `autoHotReload=true`; a manager-side module update calls `onHotReloaded()`, which replaces every old hook handle in place. The compile-only `io.github.libxposed:api:102.0.0` classes are never dexed into the APK — the framework provides them at runtime.

[Architecture and full hook table](MODULE.md#how-it-works) · [build pipeline](MODULE.md#build)

## Known limits

- **Version-locked targets:** hooks reference obfuscated names (`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`). A Muviz Edge update that renames them disables the affected features (each failure is logged individually) — the app itself never crashes.
- **Welcome toast on newer Androids:** view toasts can be restricted by framework toast policy on future Android versions; the hook still runs and everything else is unaffected.
- **English only:** the toast and credit strings are English.
- Tested on an emulator; on a physical phone you need Magisk + Zygisk + Vector/LSPosed installed first.

## Troubleshooting

| Problem | Try |
|---|---|
| No `[MuvizEdgeVIP]` lines in the framework log | Module not loaded: check it is enabled in the Vector/LSPosed manager with Muviz Edge in scope, then force-stop the app. |
| Manager says the module needs a newer API | Use Vector 2.2+ or LSPosed with API 102+ — `module.prop` declares `minApiVersion=102` |
| Module loads but a feature is missing | Check the log for that feature's `… hook ok` line; a failed hook logs its stack trace and the others still apply. |
| Module loaded, app looks unmodified | Hooks attach at process start: force-stop Muviz Edge (not just background it) or reboot. |

Framework log location (Vector): `/data/adb/lspd/log/modules_*.log`.

## Credits and license

Built with [Vector](https://github.com/JingMatrix/Vector) (JingMatrix) as the hook framework, [apktool](https://apktool.org) and [jadx](https://github.com/skylot/jadx) for analysis, and the [libxposed](https://github.com/libxposed/api) API surface.

Muviz Edge is © its developer (Sparkine). This project is not affiliated with, endorsed by, or connected to the developer in any way. Provided **for personal and educational use only** — no APKs from the Play Store are redistributed here; the module ships hooks only.
