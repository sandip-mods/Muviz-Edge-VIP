<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · **Русский** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**Xposed-модуль, который разблокирует Muviz Edge Premium во время выполнения с помощью одиннадцати хуков методов, не затрагивая оригинальный APK.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#установка)
[![Download](https://img.shields.io/badge/Download-v1.4-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="Приветственный тост внизу экрана">
<img src="docs/images/premium-credit.png" width="200" alt="Вкладка Premium с Unlimited Access и подписью">
<img src="docs/images/settings-credit.png" width="200" alt="Страница настроек с подписью и скрытыми строками">
<img src="docs/images/aod-footer-gone.png" width="200" alt="Сетка AOD заканчивается последней карточкой, без подвала">

</div>

## Возможности

- **Все премиум-паки разблокированы:** все пакеты визуализатора (линии, волны, огни, частицы), свобода цвета и свобода AOD ведут себя как купленные — без покупок, без процесса разблокировки.
- **Без рекламы:** загрузчики rewarded- и interstitial-рекламы отключены в источнике, поэтому заблокированные паки и переходы никогда не загружают и не показывают рекламу.
- **Без проверки лицензии Play:** проверка лицензии PairIP нейтрализована — без сбоев, без предупреждений об истечении срока.
- **Чистая сетка AOD:** элемент подвала "New AOD designs are in the works / Follow us / Connect with Us" никогда не создаётся, а промо-баннер виджетов удалён как из сетки AOD, так и из настроек — сетка просто заканчивается последней карточкой дизайна.
- **Чистые настройки:** строки "Check for Update" и "Contact Support" (и их разделители) скрыты, а подвал расширен на всю ширину.
- **Брендинг:** подпись "Moded By Sandip Mod's" появляется под *You have Unlimited Access* на вкладке Premium и в подвале настроек, а белый приветственный пилот с иконкой модуля показывается как настоящий системный **Toast в стандартном нижнем центральном положении** ~0,5 с после запуска, въезжает за 450 мс и исчезает через ~3 с.
- **Автообновление:** при каждом запуске приложения модуль проверяет свой `Update.json` в этом репозитории и, если доступна более новая сборка, сразу показывает диалог **Доступно обновление** в стиле YouTube — с мягким появлением (fade/scale) и кнопками-пилюлями, анимирующимися при нажатии. *Обновить* открывает страницу релиза; *Позже* закрывает диалог только на текущий сеанс (при следующем запуске он появится снова, пока обновление не установлено). Молчит без сети.
- **Ничего не перепаковано:** хуки устанавливаются при старте процесса. Целевое приложение сохраняет оригинальную подпись, свои данные и обновления из Play Store.

Каждый хук загружается независимо: если цель изменится в будущем обновлении приложения, эта функция запишет сбой в лог, а остальные продолжат работать.

Полные технические детали — таблица хуков, заметки о соответствии smali, сборка: [MODULE.md](MODULE.md) (на английском).

## Установка

1. Возьмите APK из [Releases](https://github.com/sandip-mods/Muviz-Edge-VIP/releases) или [скачайте v1.4 напрямую](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk).
2. Включите его в [Vector](https://github.com/JingMatrix/Vector) или LSPosed с **Muviz Edge** (`com.sparkine.muvizedge`) в scope.
3. Остановите Muviz Edge принудительно и откройте снова.

Требуется Android 12 или новее (это требует само целевое приложение), root с **Magisk 24+ и включённым Zygisk** для фреймворка. Сам модуль не запрашивает никаких разрешений.

## Совместимость

| Muviz Edge | Модуль | Статус |
|---|---|---|
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ Работает — проверка обновлений, мгновенный диалог при запуске, анимированные кнопки |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Работает — добавлено удаление подвала |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Работает — иконка, тост внизу |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Работает — без иконки, тост по центру |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Устарел — дефект типа возврата у стабов |

Протестировано на эмуляторе Android 13 (x86_64) с Vector 2.2 (3120) и сборкой Muviz Edge из Play Store. Muviz Edge переименовывает внутренние классы почти в каждом обновлении — когда модуль не находит цель, он отключает эту функцию и пишет в лог, а не угадывает.

## Как это работает

Модуль — обычная реализация `IXposedHookLoadPackage`. В `handleLoadPackage` он фильтрует основной процесс `com.sparkine.muvizedge` и устанавливает:

- **4 хука `XC_MethodReplacement` с постоянным возвратом** — премиум-состояние (`lh.c(String)` → `true`), загрузчик rewarded-рекламы (`lu1.a(Context, hs0)` → `void`), загрузчик interstitial-рекламы (`zs0.a(Context)` → `void`), проверка лицензии PairIP (`LicenseClient.checkLicense` → `void`);
- **1 переключение remote-config** — флаг `show_widgets_banner` (`je0.a(String)`) принудительно выставляется в `false` до чтения значения с сервера, поэтому элемент промо-баннера никогда не создаётся;
- **1 усечение адаптера** — `getItemCount` сетки дизайнов AOD (`wx1.a()`) возвращает `size + 1` вместо `size + 2`, поэтому элемент подвала (тип view 2, `screen_list_footer`) никогда не привязывается;
- **3 хука представлений** — хуки *after* в `SettingsFragment.w(...)` и `ProFragment.H(...)` скрывают строки и добавляют подписи, а хук *after* в `HomeActivity.onCreate` отвечает за приветственный тост;
- **1 хук проверки обновлений** (новое в 1.4) — *after* в `HomeActivity.onCreate`: при каждом запуске запрашивает `Update.json` и показывает диалог обновления, если существует больший `versionCode`.

Модуль только **ссылается** на API Xposed — реальную реализацию предоставляет фреймворк (legacy-мост Vector или LSPosed) во время выполнения. Это жёсткое требование Vector: если классы API скомпилированы в dex модуля, он отклоняется с сообщением *"The Xposed API classes are compiled into the module's APK"*.

[Архитектура и полная таблица хуков](MODULE.md#how-it-works) · [сборка](MODULE.md#build) (на английском)

## Известные ограничения

- **Цели, привязанные к версии:** хуки ссылаются на обфусцированные имена (`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`). Обновление Muviz Edge, которое их переименует, отключит затронутые функции (каждый сбой логируется отдельно) — само приложение никогда не падает.
- **Приветственный тост на новых Android:** будущие версии Android могут ограничивать view toasts политикой фреймворка; это скрыло бы только приветственную пилотулу — косметика, всё остальное не затронуто.
- **Только английский:** строки тоста и подписей на английском.
- Протестировано на эмуляторе; на физическом телефоне сначала нужны Magisk + Zygisk + Vector/LSPosed.

## Устранение неполадок

| Проблема | Попробуйте |
|---|---|
| Нет строк `[MuvizEdgeVIP]` в логе фреймворка | Модуль не загружен: проверьте, что он включён в менеджере Vector/LSPosed с Muviz Edge в scope, затем принудительно остановите приложение. |
| Лог менеджера говорит *"Cannot load module … Xposed API classes compiled into the APK"* | Вы используете не официальный APK из Releases — пересоберите, оставив стабы вне dex. |
| Модуль загружен, но функции нет | Найдите в логе строку `… hook ok` этой функции; упавший хук пишет свой стек, остальные применяются. |
| Модуль загружен, приложение выглядит без изменений | Хуки подключаются при старте процесса: принудительно остановите Muviz Edge (не просто сверните) или перезагрузитесь. |

Расположение лога фреймворка (Vector): `/data/adb/lspd/log/modules_*.log`.

## Благодарности и лицензия

Собрано с [Vector](https://github.com/JingMatrix/Vector) (JingMatrix) как фреймворком хуков, [apktool](https://apktool.org) и [jadx](https://github.com/skylot/jadx) для анализа и поверхностью API [libxposed](https://github.com/libxposed/api).

Muviz Edge © его разработчик (Sparkine). Этот проект не связан с разработчиком и не одобрен им. Предоставляется **только для личного и образовательного использования** — здесь не распространяются APK из Play Store; модуль содержит только хуки.
