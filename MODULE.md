# Muviz Edge VIP

**Xposed / LSPosed / Vector module for Muviz Edge 2.1.6.0**
Package: `io.github.sandip_mods.muvizedge` ?? Target: `com.sparkine.muvizedge` (versionCode 145)
Author: Sandip Mod's ?? Module version: **1.2** (versionCode 3)

Unlocks every premium pack, removes all ads and the Play license check, and adds
Sandip Mod's branding ??? **without touching the original APK**. Everything is applied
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
3. Install `MuvizEdgeVIP_v1.2.apk` like a normal app.
4. Open the LSPosed / Vector **Manager** ??? Modules ??? **Muviz Edge VIP**:
   - Toggle the module **ON**.
   - In the scope (?????? / *Recommended scope*) check **Muviz Edge** (`com.sparkine.muvizedge`).
5. Force-stop Muviz Edge (or reboot) and open it. Done.

## Features

| # | Feature | Hook | Effect |
|---|---|---|---|
| 1 | **Premium unlock** | `lh.c(String)` ??? `true` | All visualizer packs (lines, waves, lights, particles, color freedom, AOD freedom) + `all_access_pass` behave as purchased |
| 2 | **No rewarded ads** | `lu1.a(Context, hs0)` ??? void | Rewarded-ad loading disabled; locked-pack flow never shows an ad |
| 3 | **No interstitial ads** | `zs0.a(Context)` ??? void | Interstitial-ad loading disabled |
| 4 | **No license check** | `LicenseClient.checkLicense(Context)` ??? void | PairIP Play-licensing check neutralised (no crash, no expiry prompt) |
| 5 | **AOD widgets promo hidden** | `AodFragment.H(View, Bundle)` ??? after + `je0.a(String)` ??? before | The banner is a RecyclerView adapter item gated by the remote-config flag `show_widgets_banner`; the flag is forced `false` (the `H` hook is only a belt-and-braces view sweep) |
| 5b | **Settings widgets promo hidden** | `SettingsFragment.w(...)` ??? after | The static `widgets_banner_lt` view in the settings layout is set `GONE` before first display (replicates the smali mod's `D()` patch) |
| 6 | **Settings clean-up** | `SettingsFragment.w(LayoutInflater, ViewGroup, Bundle)` ??? after | Hides "Check for Update" / "Contact Support" rows + separators; widens the footer (it never grew beyond the 80 dp lottie) and inserts the **"Moded By Sandip Mod's"** credit between app name and version |
| 7 | **Premium tab credit** | `ProFragment.H(View, Bundle)` ??? after | Adds **"Moded By Sandip Mod's"** under "You have Unlimited Access" without shifting the original layout |
| 8 | **Welcome toast** | `HomeActivity.onCreate(Bundle)` ??? after | Animated white pill ("Moded By Sandip Mod's" + app icon) shown as a **real system Toast at the standard bottom-center toast position** 0.5 s after launch, slides+fades in 450 ms, auto-dismisses after ~3 s |

Feature 1???4 replicate the smali patches of the standalone mod APK
(`lh.smali`, `lu1.smali`, `zs0.smali`, `AodFragment.smali`,
`com/pairip/application/Application.smali`); features 6???8 replicate the
UI branding mods from `base_mod4`.

## How it works

The module is a plain `IXposedHookLoadPackage` implementation. In
`handleLoadPackage` it filters for the main process of
`com.sparkine.muvizedge`, then installs:

- 4 `XC_MethodReplacement` constant-return hooks (premium / ads / license),
- 3 `XC_MethodHook` *after* hooks that rearrange views (settings, premium tab,
  AOD banner),
- 1 `XC_MethodHook` *after* hook on `HomeActivity.onCreate` that posts the
  welcome **Toast** (custom view, bottom-center, entrance/exit animation) to the
  main handler.

All view edits are idempotent (`findViewWithTag` / child-count guards), so
fragment re-creation on tab switches cannot duplicate the credit views.

Because the hooks target obfuscated class names (`lh`, `lu1`, `zs0`, ???), a
Muviz Edge update that re-obfuscates will break individual hooks ??? each hook
logs its own failure to the Xposed log under the tag `MuvizEdgeVIP`.

## Build

No Gradle needed (deliberately, to keep the toolchain identical to the
smali-mod pipeline):

```
javac -source 11 -target 11 -bootclasspath android.jar ^
      -classpath xposed-api-stubs \
      -d out\classes src\com\sandipmods\muvizedge\Main.java src\de\robv\...
d8 out\classes\... --min-api 26 --output out\dex\classes.dex
aapt2 compile --dir res -o out\res.zip
aapt2 link --manifest AndroidManifest.xml -I android.jar ^
      --version-code 3 --version-name 1.2 -o out\base.apk out\res.zip
zip: add classes.dex + assets/xposed_init to out\base.apk
zipalign && apksigner sign
```

* `assets/xposed_init` contains the entry class: `io.github.sandip_mods.muvizedge.Main`
* Manifest carries the standard Xposed meta-data:
  `xposedmodule=true`, `xposedminversion=93`,
  `xposedscope=com.sparkine.muvizedge` (pre-checked scope)
* **The `de.robv.android.xposed.*` stubs are compile-time only** ??? they are kept
  out of `classes.dex` on purpose: Vector rejects any legacy module whose APK
  *defines* API classes ("The Xposed API classes are compiled into the module's
  APK"), and LSPosed behaves similarly.
* **Stub signatures must match the framework's real classes exactly**, including
  return types ??? ART resolves `invoke-static` by name + parameter types + return
  type, so a stub `findAndHookMethod(...) -> Object` fails with
  `NoSuchMethodError` against the real API which returns
  `XC_MethodHook.Unhook`.
* At runtime Vector remaps the module's `de.robv.*` references to its obfuscated
  bridge classes (`CNwM.PGzjDvPSCW.x.r.Xa.*`), so the dex only needs references.
* Signed with the same `work\muviz_mod.keystore` as the mod APKs
  (alias `muviz`, password `muvizmod123`)

## Troubleshooting

| Symptom | Fix |
|---|---|
| Module toggle not visible in Manager | Manager ??? Settings ??? enable "show modules without scope" / refresh list |
| Scope already ticked but not working | Manager meta `xposedscope` only *pre-selects*; force-stop Muviz Edge after enabling |
| App crashes on start | Check `adb logcat \| grep MuvizEdgeVIP`; a target-app update is the usual cause |
| Welcome toast missing | Toasts from a *background* app are suppressed on Android 12+ ??? always launch the app fresh (force-stop ??? open); toast appears bottom-centre ~2.5 s after launch |

## Disclaimer

For personal use / education only. This module redistributes no assets and
modifies no APK; it only alters runtime behaviour on a rooted device you own.
Not affiliated with Sparkine. Do **not** publish to Play Store.
