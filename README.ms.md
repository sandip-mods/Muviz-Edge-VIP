<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · **Bahasa Melayu**

**Modul Xposed yang membuka Muviz Edge Premium semasa runtime dengan sebelas method hook, tanpa mengubah APK asal.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#pemasangan)
[![Download](https://img.shields.io/badge/Download-v1.4-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="Toast aluan di bahagian bawah skrin">
<img src="docs/images/premium-credit.png" width="200" alt="Tab Premium dengan Unlimited Access dan kredit">
<img src="docs/images/settings-credit.png" width="200" alt="Halaman tetapan dengan kredit dan baris tersembunyi">
<img src="docs/images/aod-footer-gone.png" width="200" alt="Grid AOD berakhir di kad reka bentuk terakhir, tanpa pengaki">

</div>

## Ciri-ciri

- **Semua pakej premium terbuka:** semua pakej visualizer (garisan, gelombang, lampu, zarah), kebebasan warna dan kebebasan AOD berkelakuan seolah-olah telah dibeli — tanpa pembelian, tanpa proses pembukaan.
- **Tanpa iklan:** pemuat iklan rewarded dan interstitial dinyahaktifkan di sumbernya, jadi aliran pakej terkunci dan peralihan tidak pernah memuatkan atau memaparkan iklan.
- **Tanpa semakan lesen Play:** semakan lesen PairIP dineutralkan — tiada ranap, tiada gesaan tamat tempoh.
- **Grid AOD yang bersih:** item pengaki "New AOD designs are in the works / Follow us / Connect with Us" tidak pernah dicipta, dan banner promosi widget dibuang daripada grid AOD mahupun Tetapan — grid berakhir terus di kad reka bentuk terakhir.
- **Tetapan yang bersih:** baris "Check for Update" dan "Contact Support" (beserta pemisahnya) disembunyikan, dan pengaki dilebarkan sehingga penuh.
- **Penjenamaan:** kredit "Moded By Sandip Mod's" muncul di bawah *You have Unlimited Access* pada tab Premium dan di pengaki Tetapan, dan pil aluan putih dengan ikon modul dipaparkan sebagai **Toast sistem sebenar pada kedudukan standard bawah-tengah** ~0.5 saat selepas pelancaran, meluncur masuk dalam 450 ms dan hilang secara automatik selepas ~3 saat.
- **Kemas kini automatik:** pada setiap pelancaran aplikasi modul menyemak `Update.json` dalam repositori ini dan, apabila binaan lebih baharu wujud, memaparkan dialog **Kemas kini tersedia** gaya YouTube serta-merta — dengan pudar/skala lembut dan butang pil yang beranimasi apabila ditekan. *Kemas kini* membuka halaman siaran; *Nanti* menutupnya hanya untuk sesi itu (muncul semula pada pelancaran seterusnya selagi kemas kini masih tertunda). Senyap apabila luar talian.
- **Tiada apa-apa dibungkus semula:** hook dipasang semasa proses bermula. Aplikasi sasaran mengekalkan tandatangan asal, datanya, dan kemas kini Play Store.

Setiap hook dimuat secara berasingan: jika satu sasaran berubah dalam kemas kini aplikasi akan datang, ciri itu merekodkan kegagalan dan yang lain terus berfungsi.

Butiran teknikal penuh — jadual hook, nota pariti smali, saluran binaan: [MODULE.md](MODULE.md) (bahasa Inggeris).

## Pemasangan

1. Dapatkan APK daripada [Releases](https://github.com/sandip-mods/Muviz-Edge-VIP/releases) atau [muat turun v1.4 terus](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk).
2. Aktifkan ia dalam [Vector](https://github.com/JingMatrix/Vector) atau LSPosed dengan **Muviz Edge** (`com.sparkine.muvizedge`) dalam skop.
3. Force-stop Muviz Edge dan buka semula.

Memerlukan Android 12 atau lebih baharu (syarat aplikasi sasaran), root dengan **Magisk 24+ dan Zygisk diaktifkan** untuk rangka kerja. Modul itu sendiri tidak meminta sebarang kebenaran.

## Keserasian

| Muviz Edge | Modul | Status |
|---|---|---|
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ Berfungsi — pemeriksa kemas kini, dialog serta-merta semasa pelancaran, butang beranimasi |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Berfungsi — pembuangan pengaki ditambah |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Berfungsi — ikon pelancar, toast bawah |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Berfungsi — tanpa ikon, toast tengah |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Digantikan — cacat jenis pulangan pada stub |

Diujikan pada emulator Android 13 (x86_64) dengan Vector 2.2 (3120) dan binaan Muviz Edge dari Play Store. Muviz Edge menukar nama kelas dalamnya dalam hampir setiap kemas kini — apabila modul tidak menjumpai sasaran, ia mematikan ciri itu dan merekodkannya, bukan meneka.

## Cara ia berfungsi

Modul ini ialah pelaksanaan `IXposedHookLoadPackage` biasa. Dalam `handleLoadPackage` ia menapis proses utama `com.sparkine.muvizedge`, kemudian memasang:

- **4 hook `XC_MethodReplacement` berpulangan malar** — status premium (`lh.c(String)` → `true`), pemuat iklan rewarded (`lu1.a(Context, hs0)` → `void`), pemuat iklan interstitial (`zs0.a(Context)` → `void`), semakan lesen PairIP (`LicenseClient.checkLicense` → `void`);
- **1 pembalikan konfigurasi jauh** — bendera `show_widgets_banner` (`je0.a(String)`) dipaksa ke `false` sebelum nilai daripada pelayan dibaca, jadi item banner promosi tidak pernah dicipta;
- **1 pemangkasan penyesuai** — `getItemCount` grid reka bentuk AOD (`wx1.a()`) memulangkan `size + 1` selain `size + 2`, jadi item pengaki (jenis paparan 2, `screen_list_footer`) tidak pernah diikat;
- **3 hook paparan** — hook *after* pada `SettingsFragment.w(...)` dan `ProFragment.H(...)` yang menyembunyikan baris dan menyuntik kredit, serta hook *after* pada `HomeActivity.onCreate` untuk toast aluan;
- **1 hook semakan kemas kini** (baharu dalam 1.4) — *after* pada `HomeActivity.onCreate`: setiap pelancaran mengambil `Update.json` dan memaparkan dialog kemas kini apabila `versionCode` lebih tinggi wujud.

Modul hanya **merujuk** API Xposed — pelaksanaan sebenar disediakan oleh rangka kerja (legacy bridge Vector atau LSPosed) semasa runtime. Ini syarat keras Vector: jika kelas API dikompil ke dalam dex modul, modul ditolak dengan mesej *"The Xposed API classes are compiled into the module's APK"*.

[Seni bina dan jadual hook penuh](MODULE.md#how-it-works) · [saluran binaan](MODULE.md#build) (keduanya bahasa Inggeris)

## Had yang diketahui

- **Sasaran terkunci versi:** hook merujuk nama ter-obfuskasi (`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`). Kemas kini Muviz Edge yang menukarnya akan mematikan ciri terbabit (setiap kegagalan direkodkan berasingan) — aplikasi itu sendiri tidak pernah ranap.
- **Toast aluan pada Android baharu:** versi Android masa depan mungkin mengehadkan view toast melalui polisi toast rangka kerja; itu hanya menyembunyikan pil aluan — kosmetik, yang lain tidak terjejas.
- **Inggeris sahaja:** rentetan toast dan kredit dalam bahasa Inggeris.
- Diujikan pada emulator; pada telefon fizikal anda perlu memasang Magisk + Zygisk + Vector/LSPosed terlebih dahulu.

## Penyelesaian masalah

| Masalah | Cuba |
|---|---|
| Tiada baris `[MuvizEdgeVIP]` dalam log rangka kerja | Modul tidak dimuatkan: pastikan ia diaktifkan dalam pengurus Vector/LSPosed dengan Muviz Edge dalam skop, kemudian force-stop aplikasinya. |
| Log pengurus menulis *"Cannot load module … Xposed API classes compiled into the APK"* | Anda tidak menggunakan APK rasmi dari Releases — bina semula dengan stub di luar dex. |
| Modul dimuatkan tetapi satu ciri tiada | Cari baris `… hook ok` ciri itu dalam log; hook yang gagal merekodkan stack-nya dan hook lain tetap terpakai. |
| Modul dimuatkan, aplikasi kelihatan tanpa perubahan | Hook dilekat semasa proses bermula: force-stop Muviz Edge (jangan sekadar alihkan ke latar belakang) atau but semula. |

Lokasi log rangka kerja (Vector): `/data/adb/lspd/log/modules_*.log`.

## Kredit dan lesen

Dibina dengan [Vector](https://github.com/JingMatrix/Vector) (JingMatrix) sebagai rangka kerja hook, [apktool](https://apktool.org) dan [jadx](https://github.com/skylot/jadx) untuk analisis, serta permukaan API [libxposed](https://github.com/libxposed/api).

Muviz Edge © pembangunnya (Sparkine). Projek ini tidak berafiliasi dengan pembangunnya. Disediakan **untuk kegunaan peribadi dan pendidikan sahaja** — tiada APK Play Store diedarkan semula di sini; modul hanya mengandungi hook.
