<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Bahasa Indonesia** · [Bahasa Melayu](README.ms.md)

**Modul Xposed yang membuka Muviz Edge Premium saat runtime dengan sebelas method hook, tanpa mengubah APK asli.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#instalasi)
[![Download](https://img.shields.io/badge/Download-v1.4-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="Toast sambutan di bagian bawah layar">
<img src="docs/images/premium-credit.png" width="200" alt="Tab Premium dengan Unlimited Access dan kredit">
<img src="docs/images/settings-credit.png" width="200" alt="Halaman pengaturan dengan kredit dan baris tersembunyi">
<img src="docs/images/aod-footer-gone.png" width="200" alt="Petak AOD berakhir di kartu desain terakhir, tanpa footer">

</div>

## Fitur

- **Semua paket premium terbuka:** semua paket visualizer (garis, gelombang, lampu, partikel), kebebasan warna, dan kebebasan AOD berperilaku seolah sudah dibeli — tanpa pembelian, tanpa alur pembukaan.
- **Tanpa iklan:** pemuat iklan rewarded dan interstitial dinonaktifkan di sumbernya, sehingga alur paket terkunci dan transisi tidak pernah memuat atau menampilkan iklan.
- **Tanpa pemeriksaan lisensi Play:** pemeriksaan lisensi PairIP dinetralkan — tidak crash, tidak ada peringatan kedaluwarsa.
- **Petak AOD bersih:** item footer "New AOD designs are in the works / Follow us / Connect with Us" tidak pernah dibuat, dan banner promosi widget dihapus dari petak AOD maupun Pengaturan — petak berakhir di kartu desain terakhir.
- **Pengaturan bersih:** baris "Check for Update" dan "Contact Support" (beserta pemisahnya) disembunyikan, dan footer dilebarkan sampai penuh.
- **Branding:** kredit "Moded By Sandip Mod's" muncul di bawah *You have Unlimited Access* pada tab Premium dan di footer Pengaturan, dan pil sambutan putih dengan ikon modul tampil sebagai **Toast sistem sungguhan pada posisi standar bawah-tengah** ~0,5 detik setelah peluncuran, meluncur masuk dalam 450 md, dan hilang otomatis setelah ~3 detik.
- **Pembaruan otomatis:** pada setiap peluncuran aplikasi modul memeriksa `Update.json` di repositori ini dan, saat ada build lebih baru, langsung menampilkan dialog **Pembaruan tersedia** bergaya YouTube — dengan fade/skala lembut dan tombol pil yang beranimasi saat ditekan. *Perbarui* membuka halaman rilis; *Nanti* menutupnya hanya untuk sesi itu (muncul lagi pada peluncuran berikutnya selama pembaruan masih tertunda). Senyap saat offline.
- **Tidak ada yang dipaketkan ulang:** hook dipasang saat proses dimulai. Aplikasi target mempertahankan tanda tangan asli, datanya, dan pembaruan Play Store.

Setiap hook dimuat secara independen: jika satu target berubah pada pembaruan aplikasi mendatang, fitur itu mencatat kegagalan dan sisanya tetap bekerja.

Detail teknis lengkap — tabel hook, catatan paritas smali, pipeline build: [MODULE.md](MODULE.md) (bahasa Inggris).

## Instalasi

1. Ambil APK dari [Releases](https://github.com/sandip-mods/Muviz-Edge-VIP/releases) atau [unduh v1.4 langsung](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk).
2. Aktifkan di [Vector](https://github.com/JingMatrix/Vector) atau LSPosed dengan **Muviz Edge** (`com.sparkine.muvizedge`) dalam scope.
3. Force-stop Muviz Edge lalu buka lagi.

Butuh Android 12 atau lebih baru (syarat aplikasi target), root dengan **Magisk 24+ dan Zygisk aktif** untuk kerangka kerja. Modulnya sendiri tidak meminta izin apa pun.

## Kompatibilitas

| Muviz Edge | Modul | Status |
|---|---|---|
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ Berfungsi — pemeriksa pembaruan, dialog instan saat peluncuran, tombol beranimasi |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Berfungsi — penghapusan footer ditambahkan |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Berfungsi — ikon launcher, toast bawah |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Berfungsi — tanpa ikon, toast tengah |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Digantikan — cacat tipe kembali pada stub |

Diujikan pada emulator Android 13 (x86_64) dengan Vector 2.2 (3120) dan build Muviz Edge dari Play Store. Muviz Edge mengganti nama kelas internalnya di hampir setiap pembaruan — saat modul tidak menemukan target, ia mematikan fitur itu dan mencatatnya, bukan menebak.

## Cara kerja

Modul ini adalah implementasi `IXposedHookLoadPackage` biasa. Di `handleLoadPackage` ia menyaring proses utama `com.sparkine.muvizedge`, lalu memasang:

- **4 hook `XC_MethodReplacement` berembalian konstan** — status premium (`lh.c(String)` → `true`), pemuat iklan rewarded (`lu1.a(Context, hs0)` → `void`), pemuat iklan interstitial (`zs0.a(Context)` → `void`), pemeriksaan lisensi PairIP (`LicenseClient.checkLicense` → `void`);
- **1 pembalikan konfigurasi remote** — flag `show_widgets_banner` (`je0.a(String)`) dipaksa ke `false` sebelum nilai dari server dibaca, sehingga item banner promosi tidak pernah dibuat;
- **1 pemangkasan adapter** — `getItemCount` petak desain AOD (`wx1.a()`) mengembalikan `size + 1` alih-alih `size + 2`, sehingga item footer (tipe tampilan 2, `screen_list_footer`) tidak pernah diikat;
- **3 hook tampilan** — hook *after* pada `SettingsFragment.w(...)` dan `ProFragment.H(...)` yang menyembunyikan baris dan menyuntikkan kredit, serta hook *after* pada `HomeActivity.onCreate` untuk toast sambutan;
- **1 hook pemeriksa pembaruan** (baru di 1.4) — *after* pada `HomeActivity.onCreate`: setiap peluncuran mengambil `Update.json` dan menampilkan dialog pembaruan jika ada `versionCode` yang lebih tinggi.

Modul hanya **merujuk** API Xposed — implementasi aslinya disediakan kerangka kerja (legacy bridge Vector atau LSPosed) saat runtime. Ini syarat mutlak Vector: jika kelas API dikompilasi ke dalam dex modul, modul ditolak dengan pesan *"The Xposed API classes are compiled into the module's APK"*.

[Arsitektur dan tabel hook lengkap](MODULE.md#how-it-works) · [pipeline build](MODULE.md#build) (keduanya bahasa Inggris)

## Keterbatasan yang diketahui

- **Target terkunci versi:** hook merujuk nama ter-obfuskasi (`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`). Pembaruan Muviz Edge yang menggantinya akan mematikan fitur terkait (setiap kegagalan dicatat sendiri-sendiri) — aplikasi tidak pernah crash.
- **Toast sambutan di Android baru:** versi Android mendatang bisa membatasi view toast lewat kebijakan toast kerangka kerja; itu hanya menyembunyikan pil sambutan — kosmetik, sisanya tidak terpengaruh.
- **Hanya Inggris:** teks toast dan kredit dalam bahasa Inggris.
- Diujikan pada emulator; di ponsel fisik Anda perlu Magisk + Zygisk + Vector/LSPosed terpasang lebih dulu.

## Pemecahan masalah

| Masalah | Coba |
|---|---|
| Tidak ada baris `[MuvizEdgeVIP]` di log kerangka kerja | Modul tidak dimuat: pastikan aktif di manajer Vector/LSPosed dengan Muviz Edge dalam scope, lalu force-stop aplikasinya. |
| Log manajer menulis *"Cannot load module … Xposed API classes compiled into the APK"* | Anda tidak memakai APK resmi dari Releases — bangun ulang dengan stub di luar dex. |
| Modul dimuat tetapi satu fitur hilang | Cari baris `… hook ok` fitur itu di log; hook yang gagal mencatat stack-nya dan hook lain tetap berlaku. |
| Modul dimuat, aplikasi tampak tanpa perubahan | Hook terpasang saat proses dimulai: force-stop Muviz Edge (jangan sekadar pindahkan ke latar belakang) atau reboot. |

Lokasi log kerangka kerja (Vector): `/data/adb/lspd/log/modules_*.log`.

## Kredit dan lisensi

Dibangun dengan [Vector](https://github.com/JingMatrix/Vector) (JingMatrix) sebagai kerangka hook, [apktool](https://apktool.org) dan [jadx](https://github.com/skylot/jadx) untuk analisis, serta permukaan API [libxposed](https://github.com/libxposed/api).

Muviz Edge © pengembangnya (Sparkine). Proyek ini tidak berafiliasi dengan pengembangnya. Disediakan **hanya untuk penggunaan pribadi dan edukasi** — tidak ada APK Play Store yang didistribusikan ulang di sini; modul hanya berisi hook.
