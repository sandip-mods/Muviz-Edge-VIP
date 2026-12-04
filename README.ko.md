<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · **한국어** · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**Xposed 모듈이 11개의 메서드 훅으로 런타임에 Muviz Edge Premium을 잠금 해제하며, 원본 APK는 전혀 수정되지 않습니다.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#설치)
[![Download](https://img.shields.io/badge/Download-v1.5-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.5/MuvizEdgeVIP_v1.5.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="화면 하단에 표시되는 환영 토스트">
<img src="docs/images/premium-credit.png" width="200" alt="Unlimited Access와 크레딧이 표시된 Premium 탭">
<img src="docs/images/settings-credit.png" width="200" alt="크레딧이 표시되고 행이 숨겨진 설정 페이지">
<img src="docs/images/aod-footer-gone.png" width="200" alt="마지막 디자인 카드에서 끝나는 AOD 그리드, 푸터 없음">

</div>

## 기능

- **모든 프리미엄 팩 잠금 해제:** 모든 시각화 팩(라인, 웨이브, 라이트, 파티클), 컬러 프리덤, AOD 프리덤이 구매한 것처럼 동작합니다 — 구매도, 잠금 해제 절차도 필요 없습니다.
- **광고 없음:** 리워드 광고와 전면(interstitial) 광고 로더를 근원에서 비활성화하므로, 잠긴 팩의 흐름과 전환 화면에서 광고가 로드되거나 표시되지 않습니다.
- **Play 라이선스 검사 없음:** PairIP 라이선스 검사를 무력화 — 크래시도, 만료 알림도 없습니다.
- **깔끔한 AOD 그리드:** "New AOD designs are in the works / Follow us / Connect with Us" 푸터 항목은 아예 생성되지 않고, AOD 그리드와 설정 양쪽에서 위젯 프로모션 배너가 제거됩니다 — 그리드는 마지막 디자인 카드에서 끝납니다.
- **깔끔한 설정:** "Check for Update"와 "Contact Support" 행(및 구분선)을 숨기고, 푸터를 전체 폭으로 넓힙니다.
- **브랜딩:** Premium 탭의 *You have Unlimited Access* 아래와 설정 푸터에 "Moded By Sandip Mod's" 크레딧이 표시되고, 실행 약 0.5초 후 모듈 아이콘이 들어간 흰색 환영 필이 표준 **하단 중앙 위치에 실제 시스템 Toast로** 나타나 450ms 동안 슬라이드 인하며 약 3초 후 자동으로 사라집니다.
- **자동 업데이트:** 앱을 열 때마다 모듈이 이 저장소의 `Update.json`을 확인하고, 더 새로운 빌드가 있으면 YouTube 스타일의 **업데이트 가능** 대화상자를 실행 즉시 표시합니다 — 부드러운 페이드/스케일 인과 누르면 애니메이션되는 알약형 버튼 포함. *업데이트*는 릴리스 페이지를 열고, *나중에*는 그 세션에만 닫습니다(업데이트가 대기 중이면 다음 실행 시 다시 나타납니다). 오프라인일 때는 조용합니다.
- **재패킹 없음:** 훅은 프로세스 시작 시 설치됩니다. 대상 앱은 원본 서명, 데이터, Play 스토어 업데이트를 그대로 유지합니다.

각 훅은 독립적으로 로드됩니다. 이후 앱 업데이트에서 대상이 바뀌면 그 기능은 실패를 로그에 기록하고 나머지는 계속 동작합니다.

전체 기술 세부사항 — 훅 표, smali 대응 노트, 빌드 파이프라인: [MODULE.md](MODULE.md) (영어).

## Install

1. Install the Vector or LSPosed module zip, and reboot.
2. Download `MuvizEdgeVIP_v1.5.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases) and install it like a normal app.
   - Coming from the old package `com.sandipmods.muvizedge` (v1.3 or earlier)? Uninstall it first — the package name changed.
3. Open the Vector/LSPosed **Manager → Modules → Muviz Edge VIP**:
   - Toggle the module **on**;
   - In the scope, check **Muviz Edge** (`com.sparkine.muvizedge`).
4. Force-stop Muviz Edge (or reboot) and open it. Done.

## 호환성

| Muviz Edge | 모듈 | 상태 |
|---|---|---|
| 2.1.6.0 (145) | 1.5 (build 6) | ✅ 동작 — 업데이트 검사기, 실행 시 즉시 대화상자, 애니메이션 버튼 |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ 동작 — 푸터 제거 추가 |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ 동작 — 런처 아이콘, 하단 토스트 |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ 동작 — 아이콘 없음, 중앙 토스트 |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ 대체됨 — 스텁 반환 타입 버그 |

Android 13 에뮬레이터(x86_64), Vector 2.2 (3120), Play 스토어 빌드의 Muviz Edge에서 테스트했습니다. Muviz Edge는 대부분의 업데이트에서 내부 클래스 이름을 바꿉니다 — 모듈이 대상을 찾지 못하면 추측 대신 그 기능을 끄고 로그를 남깁니다.

## 작동 방식

모듈은 최신 **libxposed API 102**(`io.github.libxposed.api`, Vector 2.2+ / LSPosed API 102 이상)를 사용합니다. `onPackageReady`는 `com.sparkine.muvizedge`의 메인 프로세스만 처리하고 그 외 프로세스에서는 즉시 분리하며, 리플렉션과 `hook(member).intercept(...)`로 10개의 인터셉터를 설치합니다:

- **상수 반환 인터셉터 4개** — 프리미엄 상태(`lh.c(String)` → `true`), 리워드 광고 로더(`lu1.a(Context, hs0)` → `null`), 전면 광고 로더(`zs0.a(Context)` → `null`), PairIP 라이선스 검사(`LicenseClient.checkLicense` → `null`);
- **원격 설정 플립 1개** — `show_widgets_banner` 플래그(`je0.a(String)`)를 서버 값을 읽기 전에 `false`로 강제하여 프로모 배너 항목이 생성되지 않습니다;
- **어댑터 트림 1개** — AOD 그리드의 `getItemCount`(`wx1.a()`)가 `size + 2` 대신 `size + 1`을 반환하여 푸터 항목(뷰 타입 2, `screen_list_footer`)이 바인딩되지 않습니다;
- **뷰 인터셉터 3개** — `AodFragment.H(...)`, `SettingsFragment.w(...)`, `ProFragment.H(...)`가 원본 레이아웃 인플레이트 후 배너와 행을 숨기고 크레딧을 삽입합니다;
- **홈 액티비티 인터셉터 1개** — `HomeActivity.onCreate`에서 환영 토스트와 업데이트 확인(1.4 신규)을 함께 실행합니다.

`module.prop`은 `exceptionMode=protective`와 `autoHotReload=true`를 활성화합니다. 매니저에서 모듈을 업데이트하면 모든 훅이 제자리에서 교체됩니다. 컴파일 전용 API 클래스는 APK dex에 포함되지 않습니다.

[아키텍처와 전체 훅 표](MODULE.md#how-it-works) · [빌드 파이프라인](MODULE.md#build) (모두 영어)

## 알려진 한계

- **버전 고정 대상:** 훅은 난독화된 이름(`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`)을 참조합니다. 이를 바꾸는 Muviz Edge 업데이트는 해당 기능을 비활성화합니다(각 실패는 개별적으로 기록) — 앱 자체는 절대 크래시하지 않습니다.
- **새 Android에서의 환영 토스트:** 미래의 Android 버전은 프레임워크 토스트 정책으로 뷰 토스트를 제한할 수 있습니다. 그 경우 환영 필만 숨겨집니다 — 외관상 문제일 뿐 다른 것은 영향을 받지 않습니다.
- **영어 전용:** 토스트와 크레딧 문자열은 영어입니다.
- 에뮬레이터에서 테스트했습니다. 실제 폰에서는 Magisk + Zygisk + Vector/LSPosed를 먼저 설치해야 합니다.

## 문제 해결

| 문제 | 시도할 것 |
|---|---|
| 프레임워크 로그에 `[MuvizEdgeVIP]` 줄이 없음 | 모듈이 로드되지 않음: Vector/LSPosed 매니저에서 활성화되어 있고 스코프에 Muviz Edge가 있는지 확인한 뒤 앱을 강제 종료하세요. |
| 매니저 로그에 *"Cannot load module … Xposed API classes compiled into the APK"*라고 표시됨 | 공식 Release APK가 아닙니다 — API 스텁을 dex 밖에 두고 다시 빌드하세요. |
| 모듈은 로드되지만 기능이 빠짐 | 로그에서 그 기능의 `… hook ok` 줄을 찾아보세요. 실패한 훅은 스택을 기록하고 나머지 훅은 여전히 적용됩니다. |
| 모듈은 로드되었는데 앱이 변한 것 같지 않음 | 훅은 프로세스 시작 시 연결됩니다: Muviz Edge를 강제 종료하거나(백그라운드로만 넘기지 말고) 재부팅하세요. |

프레임워크 로그 위치(Vector): `/data/adb/lspd/log/modules_*.log`.

## 크레딧 및 라이선스

훅 프레임워크로 [Vector](https://github.com/JingMatrix/Vector)(JingMatrix), 분석에 [apktool](https://apktool.org)과 [jadx](https://github.com/skylot/jadx), API 서피스로 [libxposed](https://github.com/libxposed/api)를 사용하여 제작되었습니다.

Muviz Edge는 그 개발사(Sparkine)의 저작물입니다. 이 프로젝트는 개발사와 제휴하거나 승인받지 않았습니다. **개인 및 교육 목적으로만** 제공됩니다 — Play 스토어의 APK를 여기서 재배포하지 않으며, 모듈은 훅만 포함합니다.
