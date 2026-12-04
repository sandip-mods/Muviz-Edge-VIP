# Muviz Edge VIP

**Xposed / LSPosed / Vector module for Muviz Edge 2.1.6.0**
Package: `io.github.sandip_mods.muvizedge` — Target: `com.sparkine.muvizedge` (versionCode 145)
Author: Sandip Mod's — Module version: **1.5** (versionCode 6) — libxposed API 102

Unlocks every premium pack, removes all ads and the Play license check, and adds
Sandip Mod's branding — **without touching the original APK**. Everything is applied
at runtime through method hooks, so the target app stays exactly as the Play Store
delivered it (original signature intact, still gets Play updates).

---

## Requirements

| Requirement | Detail |
|---|---|
| Android | 8.0+ (Oreo, API 26). Target app itself needs Android 12+ |
| Root | Magisk 24+ with **Zygisk enabled** |
| Framework | LSPosed (Zygisk) **or** Vector (`org.matrix.vector`) |
| Target app | Muviz Edge **2.1.6.0** from Play Store. Other versions may partially work (hooks log failures per-feature) |

## Installation

1. Install Magisk and enable **Zygisk** in Magisk settings, then reboot.
2. Install the LSPosed / Vector Zygisk module zip in Magisk, then reboot.
3. Install `MuvizEdgeVIP_v1.5.apk` like a normal app.
4. Open the LSPosed / Vector **Manager** → Modules → **Muviz Edge VIP**:
   - Toggle the module **ON**.
   - In the scope (scope / *Recommended scope*) check **Muviz Edge** (`com.sparkine.muvizedge`).
5. Force-stop Muviz Edge (or reboot) and open it. Done.

## Features

| # | Feature | Hook | Effect |
|---|---|---|---|
| 1 | **Premium unlock** | `lh.c(String)` → `true` | All visualizer packs (lines, waves, lights, particles, color freedom, AOD freedom) + `all_access_pass` behave as purchased |
| 2 | **No rewarded ads** | `lu1.a(Context, hs0)` → void | Rewarded-ad loading disabled; locked-pack flow never shows an ad |
| 3 | **No interstitial ads** | `zs0.a(Context)` → void | Interstitial-ad loading disabled |
| 4 | **No license check** | `LicenseClient.checkLicense(Context)` → void | PairIP Play-licensing check neutralised (no crash, no expiry prompt) |
| 5 | **AOD widgets promo hidden** | `AodFragment.H(View, Bundle)` → after + `je0.a(String)` → before | The banner is a RecyclerView adapter item gated by the remote-config flag `show_widgets_banner`; the flag is forced `false` (the `H` hook is only a belt-and-braces view sweep) |
| 5b | **Settings widgets promo hidden** | `SettingsFragment.w(...)` → after | The static `widgets_banner_lt` view in the settings layout is set `GONE` before first display (replicates the smali mod's `D()` patch) |
| 6 | **Settings clean-up** | `SettingsFragment.w(LayoutInflater, ViewGroup, Bundle)` → after | Hides "Check for Update" / "Contact Support" rows + separators; widens the footer (it never grew beyond the 80 dp lottie) and inserts the **"Moded By Sandip Mod's"** credit between app name and version |
| 7 | **Premium tab credit** | `ProFragment.H(View, Bundle)` → after | Adds **"Moded By Sandip Mod's"** under "You have Unlimited Access" without shifting the original layout |
| 8 | **Welcome toast** | `HomeActivity.onCreate(Bundle)` → after | Animated white pill ("Moded By Sandip Mod's" + app icon) shown as a **real system Toast at the standard bottom-center toast position** 0.5 s after launch, slides+fades in 450 ms, auto-dismisses after ~3 s |
| 9 | **AOD grid footer removed** | `wx1.a()` → `size + 1` | The "New AOD designs are in the works / Follow us / Connect with Us" footer item (view type 2) is never created — the grid ends at the last design card (smali-mod parity) |
| 10 | **Update checker** | `HomeActivity.onCreate(Bundle)` → after | On every app open fetch `Update.json` from the module repo; if a newer build exists, show the **Update available** dialog **right at launch** (cached answer, re-checked in the background) on every launch — *Later* hides it only for the current session, *Update* opens the release page in the browser. Card fades/scales in, pill buttons animate on press. Silent on any failure |

Feature 1–4 replicate the smali patches of the standalone mod APK
(`lh.smali`, `lu1.smali`, `zs0.smali`, `AodFragment.smali`,
`com/pairip/application/Application.smali`); features 5–8 replicate the
UI branding mods from `base_mod4`; feature 9 is 1:1 parity with the smali
footer removal; feature 10 is new in 1.4. Version 1.5 migrates the module to the
modern **libxposed API 102** (`io.github.libxposed.api`) with full hot-reload
support — no behaviour changed.

## Update checker

The module checks for its own updates on **every app open**, and a known update is shown instantly at launch from the previous check's cached answer. It fetches:

```
https://raw.githubusercontent.com/sandip-mods/Muviz-Edge-VIP/main/Update.json
```

`Update.json` format:

```json
{
  "versionCode": 6,
  "versionName": "1.5",
  "url": "https://github.com/sandip-mods/Muviz-Edge-VIP/releases/latest"
}
```

- If `versionCode` is **greater** than the installed module's versionCode, the
  "Update available" dialog is shown (white rounded card, bold title, message
  "Muviz Edge VIP v… is ready. You have v…", black **Update** pill and grey
  **Later** pill). *Update* opens the release page in the browser.
- The dialog comes back on **every app launch** while an update is pending —
  "Later" only dismisses it for the current session. It appears immediately
  when the app opens (the card fades/scales in and the pills slide in; each
  pill dips and springs back when pressed).
- Failures (offline, HTTP error, malformed JSON) are silent and never affect
  the target app.
- The publish flow for a new module version: bump `versionCode`/`versionName` in
  `Main.java`, build, publish the release, then update `Update.json` in the repo
  (`versionCode`, `versionName`, `url`).

## How it works

The module targets **libxposed API 102** (Vector 2.2+ / LSPosed API ≥ 102) and
extends `io.github.libxposed.api.XposedModule`. The entry class is declared in
`META-INF/xposed/java_init.list`; `onPackageReady` filters for the main process
of `com.sparkine.muvizedge` and detaches immediately everywhere else, then
installs 10 interceptors through reflection and
`hook(member).intercept(chain -> ...)`:

- 4 constant-return interceptors (premium / rewarded ads / interstitial ads /
  license),
- 1 remote-config flip (`je0.a("show_widgets_banner")` → `false`),
- 1 adapter trim (`wx1.a()` → `size + 1`, footer item never created),
- 4 view/lifecycle interceptors (AOD banner sweep, settings clean-up,
  premium-tab credit, welcome **Toast** + update check merged on
  `HomeActivity.onCreate`).

`module.prop` declares `staticScope=false`, `exceptionMode=protective` and
`autoHotReload=true`; `onHotReloading()` allows reloads and `onHotReloaded()`
replaces every old `HookHandle` via `replaceHook(...)`, so updating the module
in the manager keeps all hooks alive without reopening the app.

All view edits are idempotent (`findViewWithTag` / child-count guards), so
fragment re-creation on tab switches cannot duplicate the credit views.

Because the hooks target obfuscated class names (`lh`, `lu1`, `zs0`, `wx1`,
`je0`, …), a Muviz Edge update that re-obfuscates will break individual hooks —
each hook logs its own failure to the Xposed log under the tag `MuvizEdgeVIP`.

## Build

No Gradle needed (the repo keeps the manual toolchain):

```
javac --release 11 -classpath libs\api-102.0.0.aar\classes.jar;android.jar ^
      -d out\classes src\io\github\sandip_mods\muvizedge\Main.java
d8 out\classes --min-api 26 --output out\dex\classes.dex
aapt2 compile --dir res -o out\res.zip
aapt2 link --manifest AndroidManifest.xml -I android.jar ^
      --version-code 6 --version-name 1.5 -o out\base.apk out\res.zip
zip: add classes.dex + META-INF/xposed/{module.prop,java_init.list,scope.list}
zipalign && apksigner sign
```

* `libs/api-102.0.0.aar` is compile-only (extract its `classes.jar` at build
  time); the API classes are **never** dexed into the module — the framework
  provides them at runtime.
* `src/main/resources/META-INF/xposed/module.prop` declares:
  `minApiVersion=102`, `targetApiVersion=102`, `staticScope=false`,
  `exceptionMode=protective`, `autoHotReload=true`.
* `java_init.list` holds the entry class
  `io.github.sandip_mods.muvizedge.Main`; `scope.list` holds the default scope
  `com.sparkine.muvizedge`.
* The legacy Xposed meta-data and `assets/xposed_init` are gone; the manifest
  only carries the app label, icon and description
  (`@string/module_description`).
* `proguard-rules.pro` keeps any `XposedModule` subclass and rewrites the
  `java_init.list` entry if obfuscation is ever enabled.
* Signed with the same `work\muviz_mod.keystore` as the mod APKs
  (alias `muviz`, password `muvizmod123`).

## Troubleshooting

| Symptom | Fix |
|---|---|
| Module toggle not visible in Manager | Manager → Settings → enable "show modules without scope" / refresh list |
| Scope already ticked but not working | `scope.list` only *pre-selects* the app; force-stop Muviz Edge after enabling |
| App crashes on start | Check `adb logcat \| grep MuvizEdgeVIP`; a target-app update is the usual cause |
| Welcome toast missing | Toasts from a *background* app are suppressed on Android 12+ — always launch the app fresh (force-stop → open); toast appears bottom-centre ~2.5 s after launch |
| Update dialog never appears | It only appears when `Update.json` has a higher `versionCode` than the installed module. Check the log (`update.json fetched: versionCode=…` / `module is up to date`) |

## Disclaimer

For personal use / education only. This module redistributes no assets and
modifies no APK; it only alters runtime behaviour on a rooted device you own.
Not affiliated with Sparkine. Do **not** publish to Play Store.
