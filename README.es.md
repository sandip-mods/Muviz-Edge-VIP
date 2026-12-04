<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Español** · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**Un módulo Xposed que desbloquea Muviz Edge Premium en tiempo de ejecución con once hooks de métodos, sin tocar el APK original.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#instalación)
[![Download](https://img.shields.io/badge/Download-v1.4-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="Toast de bienvenida en la parte inferior de la pantalla">
<img src="docs/images/premium-credit.png" width="200" alt="Pestaña Premium con Unlimited Access y el crédito">
<img src="docs/images/settings-credit.png" width="200" alt="Página de ajustes con el crédito y filas ocultas">
<img src="docs/images/aod-footer-gone.png" width="200" alt="Cuadrícula AOD que termina en la última tarjeta, sin pie">

</div>

## Funciones

- **Todos los paquetes premium desbloqueados:** todos los paquetes de visualizador (líneas, ondas, luces, partículas), libertad de color y libertad AOD se comportan como comprados — sin compras, sin flujo de desbloqueo.
- **Sin anuncios:** los cargadores de anuncios recompensados e intersticiales se desactivan en el origen, por lo que los flujos de paquetes bloqueados y las transiciones nunca cargan ni muestran un anuncio.
- **Sin comprobación de licencia de Play:** la comprobación de licencia PairIP se neutraliza — sin fallos, sin aviso de caducidad.
- **Cuadrícula AOD limpia:** el elemento de pie "New AOD designs are in the works / Follow us / Connect with Us" nunca se crea, y el banner promocional de widgets se elimina tanto de la cuadrícula AOD como de los ajustes — la cuadrícula simplemente termina en la última tarjeta de diseño.
- **Ajustes limpios:** las filas "Check for Update" y "Contact Support" (y sus separadores) se ocultan, y el pie se ensancha a todo el ancho.
- **Marca:** un crédito "Moded By Sandip Mod's" aparece bajo *You have Unlimited Access* en la pestaña Premium y en el pie de ajustes, y una píldora blanca de bienvenida con el icono del módulo se muestra como un **Toast real del sistema en la posición estándar inferior centrada** ~0,5 s después del inicio, deslizándose en 450 ms y desapareciendo tras ~3 s.
- **Actualización automática:** en cada inicio de la app el módulo consulta su `Update.json` en este repositorio y, cuando hay una versión más nueva, muestra al instante el diálogo **Actualización disponible** estilo YouTube — con un suave fundido/escala y botones tipo píldora que se animan al pulsar. *Actualizar* abre la página de la versión; *Más tarde* lo descarta solo para esa sesión (vuelve a aparecer en el siguiente inicio mientras la actualización siga pendiente). Silencioso sin conexión.
- **Nada reempaquetado:** los hooks se instalan al iniciar el proceso. La app objetivo conserva su firma original, sus datos y sus actualizaciones de Play Store.

Cada hook se carga de forma independiente: si un objetivo cambia en una futura actualización de la app, esa función registra un fallo y las demás siguen funcionando.

Detalles técnicos completos — tabla de hooks, notas de paridad smali, proceso de compilación: [MODULE.md](MODULE.md) (en inglés).

## Instalación

1. Obtén el APK de [Releases](https://github.com/sandip-mods/Muviz-Edge-VIP/releases) o [descarga la v1.4 directamente](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk).
2. Actívalo en [Vector](https://github.com/JingMatrix/Vector) o LSPosed con **Muviz Edge** (`com.sparkine.muvizedge`) en el ámbito.
3. Fuerza la detención de Muviz Edge y ábrelo de nuevo.

Necesita Android 12 o más reciente (lo exige la app objetivo), root con **Magisk 24+ y Zygisk activado** para el framework. El módulo en sí no pide ningún permiso.

## Compatibilidad

| Muviz Edge | Módulo | Estado |
|---|---|---|
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ Funcionando — comprobador de actualizaciones, diálogo instantáneo al inicio, botones animados |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Funcionando — eliminación del pie añadida |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Funcionando — icono, toast inferior |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Funcionando — sin icono, toast centrado |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Sustituido — fallo de tipo de retorno en stubs |

Probado en un emulador de Android 13 (x86_64) con Vector 2.2 (3120) y la compilación de Muviz Edge de Play Store. Muviz Edge renombra sus clases internas en la mayoría de actualizaciones — cuando el módulo no encuentra un objetivo, desactiva esa función y lo registra, en lugar de adivinar.

## Cómo funciona

El módulo es una implementación sencilla de `IXposedHookLoadPackage`. En `handleLoadPackage` filtra el proceso principal de `com.sparkine.muvizedge` e instala:

- **4 hooks `XC_MethodReplacement` de retorno constante** — estado premium (`lh.c(String)` → `true`), cargador de anuncios recompensados (`lu1.a(Context, hs0)` → `void`), cargador de anuncios intersticiales (`zs0.a(Context)` → `void`), comprobación de licencia PairIP (`LicenseClient.checkLicense` → `void`);
- **1 inversión de configuración remota** — el flag `show_widgets_banner` (`je0.a(String)`) se fuerza a `false` antes de leer el valor del servidor, por lo que el elemento banner del adaptador nunca se crea;
- **1 recorte de adaptador** — el `getItemCount` de la cuadrícula de diseños AOD (`wx1.a()`) devuelve `size + 1` en lugar de `size + 2`, por lo que el elemento de pie (tipo de vista 2, `screen_list_footer`) nunca se enlaza;
- **3 hooks de vistas** — hooks *after* en `SettingsFragment.w(...)` y `ProFragment.H(...)` que ocultan filas e inyectan créditos, y un hook *after* en `HomeActivity.onCreate` para el toast de bienvenida;
- **1 hook de comprobación de actualizaciones** (nuevo en 1.4) — *after* en `HomeActivity.onCreate`: en cada inicio consulta `Update.json` y muestra el diálogo de actualización cuando existe un `versionCode` mayor.

El módulo solo **referencia** la API de Xposed — la implementación real la proporciona el framework (el puente legacy de Vector o LSPosed) en tiempo de ejecución. Es un requisito estricto con Vector: si las clases de la API se compilan en el dex del módulo, este es rechazado con *"The Xposed API classes are compiled into the module's APK"*.

[Arquitectura y tabla completa de hooks](MODULE.md#how-it-works) · [proceso de compilación](MODULE.md#build) (en inglés)

## Límites conocidos

- **Objetivos ligados a la versión:** los hooks referencian nombres ofuscados (`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`). Una actualización de Muviz Edge que los renombra desactiva las funciones afectadas (cada fallo se registra individualmente) — la app nunca se cierra.
- **Toast de bienvenida en Androids nuevos:** las versiones futuras de Android pueden restringir los view toasts por política del framework; eso solo ocultaría la píldora de bienvenida — cosmético, todo lo demás no se ve afectado.
- **Solo inglés:** los textos del toast y de los créditos están en inglés.
- Probado en un emulador; en un teléfono físico necesitas Magisk + Zygisk + Vector/LSPosed instalados primero.

## Solución de problemas

| Problema | Prueba |
|---|---|
| No hay líneas `[MuvizEdgeVIP]` en el log del framework | Módulo no cargado: comprueba que está activado en el gestor Vector/LSPosed con Muviz Edge en el ámbito, y fuerza la detención de la app. |
| El log del gestor dice *"Cannot load module … Xposed API classes compiled into the APK"* | No estás usando un APK oficial de Releases — recompila manteniendo los stubs fuera del dex. |
| El módulo carga pero falta una función | Busca en el log la línea `… hook ok` de esa función; un hook fallido registra su pila y los demás se aplican igualmente. |
| El módulo carga, la app parece sin cambios | Los hooks se adjuntan al inicio del proceso: fuerza la detención de Muviz Edge (no lo dejes solo en segundo plano) o reinicia. |

Ubicación del log del framework (Vector): `/data/adb/lspd/log/modules_*.log`.

## Créditos y licencia

Construido con [Vector](https://github.com/JingMatrix/Vector) (JingMatrix) como framework de hooks, [apktool](https://apktool.org) y [jadx](https://github.com/skylot/jadx) para el análisis, y la superficie de API de [libxposed](https://github.com/libxposed/api).

Muviz Edge es © de su desarrollador (Sparkine). Este proyecto no está afiliado ni respaldado por el desarrollador. Proporcionado **solo para uso personal y educativo** — no se redistribuye ningún APK de Play Store aquí; el módulo solo incluye hooks.
