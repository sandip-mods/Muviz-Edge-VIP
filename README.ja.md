<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · **日本語** · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**Xposed モジュールが 11 個のメソッドフックで実行時に Muviz Edge Premium を解放します。元の APK は一切変更しません。**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#インストール)
[![Download](https://img.shields.io/badge/Download-v1.5-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.5/MuvizEdgeVIP_v1.5.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="画面下部に表示されるウェルカムトースト">
<img src="docs/images/premium-credit.png" width="200" alt="Unlimited Access とクレジットが表示された Premium タブ">
<img src="docs/images/settings-credit.png" width="200" alt="クレジットが表示され、行が非表示にされた設定ページ">
<img src="docs/images/aod-footer-gone.png" width="200" alt="最後のデザインカードで終わる AOD グリッド、フッターなし">

</div>

## 機能

- **すべてのプレミアムパックを解放：** すべてのビジュアライザーパック（ライン、ウェーブ、ライト、パーティクル）、カラーフリーダム、AOD フリーダムが購入済みとして動作します——購入も解決フローも不要。
- **広告なし：** リワード広告とインタースティシャル広告のローダーを源で無効化するため、ロックされたパックのフローや遷移で広告が読み込まれることも表示されることもありません。
- **Play ライセンスチェックなし：** PairIP ライセンスチェックを無効化——クラッシュも期限切れのプロンプトもありません。
- **クリーンな AOD グリッド：** 「New AOD designs are in the works / Follow us / Connect with Us」のフッターアイテムは生成されず、AOD グリッドと設定の両方からウィジェットのプロモバナーが削除されます——グリッドは最後のデザインカードで終わります。
- **クリーンな設定：** 「Check for Update」「Contact Support」の行（とセパレーター）を非表示にし、フッターを全幅に広げます。
- **ブランディング：** Premium タブの *You have Unlimited Access* の下と設定のフッターに「Moded By Sandip Mod's」のクレジットが表示され、起動約 0.5 秒後にはモジュールアイコン入りの白いウェルカムピルが標準の**下部中央の位置に本物のシステム Toast として**表示され、450 ミリ秒でスライドインし、約 3 秒で自動的に消えます。
- **自動アップデート：** アプリを起動するたびに本リポジトリの `Update.json` を確認し、新しいビルドがある場合は YouTube 風の**アップデートあり**ダイアログを起動直後に表示します——柔らかなフェード/スケールインと、押すとアニメーションするピル型ボタン付き。*アップデート*でリリースページを開き、*後で*はそのセッションだけ閉じます（アップデートが保留中なら次回の起動時に再表示されます）。オフライン時は何も表示しません。
- **再パッキングなし：** フックはプロセスの起動時にインストールされます。対象アプリは元の署名・データ・Play ストアの更新をそのまま保ちます。

各フックは独立して読み込まれます。将来のアプリ更新でターゲットが変わると、その機能は失敗をログに記録し、他の機能は引き続き動作します。

技術詳細の全文——フック表、smali 対応メモ、ビルドパイプライン：[MODULE.md](MODULE.md)（英語）。

## Install

1. Install the Vector or LSPosed module zip, and reboot.
2. Download `MuvizEdgeVIP_v1.5.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases) and install it like a normal app.
   - Coming from the old package `com.sandipmods.muvizedge` (v1.3 or earlier)? Uninstall it first — the package name changed.
3. Open the Vector/LSPosed **Manager → Modules → Muviz Edge VIP**:
   - Toggle the module **on**;
   - In the scope, check **Muviz Edge** (`com.sparkine.muvizedge`).
4. Force-stop Muviz Edge (or reboot) and open it. Done.

## 互換性

| Muviz Edge | モジュール | 状態 |
|---|---|---|
| 2.1.6.0 (145) | 1.5 (build 6) | ✅ 動作 — アップデートチェッカー、起動時の即時ダイアログ、アニメーションボタン |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ 動作 — フッター除去を追加 |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ 動作 — アイコン、下部トースト |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ 動作 — アイコンなし、中央トースト |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ 廃止 — スタブの戻り値型の不具合 |

Android 13 エミュレーター（x86_64）、Vector 2.2 (3120)、Play ストア版 Muviz Edge でテスト済み。Muviz Edge はほとんどの更新で内部クラス名を変更します——モジュールがターゲットを見つけられないときは、その機能を無効にしてログに記録し、推測で動作することはありません。

## 仕組み

モジュールはモダンな **libxposed API 102**（`io.github.libxposed.api`、Vector 2.2+ / LSPosed API 102 以上）を使用します。`onPackageReady` は `com.sparkine.muvizedge` のメインプロセスだけを対象にし、それ以外では直ちにデタッチして、リフレクションと `hook(member).intercept(...)` で 10 個のインターセプターをインストールします：

- **定数返却インターセプター ×4** — プレミアム状態（`lh.c(String)` → `true`）、リワード広告ローダー（`lu1.a(Context, hs0)` → `null`）、インタースティシャル広告ローダー（`zs0.a(Context)` → `null`）、PairIP ライセンスチェック（`LicenseClient.checkLicense` → `null`）；
- **リモート設定の反転 ×1** — `show_widgets_banner` フラグ（`je0.a(String)`）をサーバー値の読み取り前に `false` へ強制し、プロモバナー項目を作らせません；
- **アダプターの切り詰め ×1** — AOD グリッドの `getItemCount`（`wx1.a()`）が `size + 2` ではなく `size + 1` を返し、フッター項目（ビュータイプ 2、`screen_list_footer`）をバインドしません；
- **ビューのインターセプター ×3** — `AodFragment.H(...)`、`SettingsFragment.w(...)`、`ProFragment.H(...)` が元のレイアウト展開後にバナーと行を隠し、クレジットを挿入します；
- **ホームアクティビティのインターセプター ×1** — `HomeActivity.onCreate` でウェルカム Toast と更新チェック（1.4 の新機能）をまとめて実行します。

`module.prop` は `exceptionMode=protective` と `autoHotReload=true` を有効にします。マネージャーでモジュールを更新すると、すべてのフックがその場で置き換えられます。コンパイル専用の API クラスは APK の dex に含まれません。

[アーキテクチャとフック表の全文](MODULE.md#how-it-works) · [ビルドパイプライン](MODULE.md#build)（いずれも英語）

## 既知の制限

- **バージョン固定のターゲット：** フックは難読化された名前（`lh.c`、`lu1.a`、`zs0.a`、`wx1.a`、`je0.a`）を参照します。それらを変更する Muviz Edge の更新は該当機能を無効化します（失敗は個別にログ記録）——アプリ自体がクラッシュすることはありません。
- **新しい Android でのウェルカムトースト：** 将来の Android バージョンではフレームワークの Toast ポリシーによりビュートーストが制限される可能性があります。その場合はウェルカムピルだけが隠れます——見た目だけの問題で、他には影響しません。
- **英語のみ：** トーストとクレジットの文字列は英語です。
- エミュレーターでテスト済み。実機では Magisk + Zygisk + Vector/LSPosed を先にインストールする必要があります。

## トラブルシューティング

| 問題 | 試すこと |
|---|---|
| フレームワークログに `[MuvizEdgeVIP]` の行がない | モジュールが読み込まれていません：Vector/LSPosed マネージャーで有効化され、スコープに Muviz Edge があるか確認し、アプリを強制停止してください。 |
| マネージャーのログに *「Cannot load module … Xposed API classes compiled into the APK」* | 公式 Release APK を使っていません——API スタブを dex の外に保って再ビルドしてください。 |
| モジュールは読み込まれるが機能がない | その機能の `… hook ok` 行をログで探してください。失敗したフックはスタックトレースを記録し、他のフックは引き続き適用されます。 |
| モジュールは読み込まれるがアプリに変化がない | フックはプロセスの起動時にアタッチされます：Muviz Edge を強制停止する（バックグラウンドに移すだけにしない）か、再起動してください。 |

フレームワークログの場所（Vector）：`/data/adb/lspd/log/modules_*.log`。

## クレジットとライセンス

フックフレームワークとして [Vector](https://github.com/JingMatrix/Vector)（JingMatrix）、解析に [apktool](https://apktool.org) と [jadx](https://github.com/skylot/jadx)、API サーフェスとして [libxposed](https://github.com/libxposed/api) を使用しています。

Muviz Edge はその開発元（Sparkine）の著作物です。本プロジェクトは開発元と提携・承認関係にありません。**個人および教育目的のみ**で提供されています——Play ストアの APK をここで再配布することはありません。モジュールはフックのみを含みます。
