<div align="center">

<img src="docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · **Português** · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**Um módulo Xposed que desbloqueia o Muviz Edge Premium em tempo de execução com onze hooks de métodos, sem tocar no APK original.**

[![Release](https://img.shields.io/github/v/release/sandip-mods/Muviz-Edge-VIP?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Muviz-Edge-VIP/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#instalação)
[![Download](https://img.shields.io/badge/Download-v1.4-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk)

<img src="docs/images/welcome-toast.png" width="200" alt="Toast de boas-vindas na parte inferior da tela">
<img src="docs/images/premium-credit.png" width="200" alt="Aba Premium com Unlimited Access e o crédito">
<img src="docs/images/settings-credit.png" width="200" alt="Página de configurações com o crédito e linhas ocultas">
<img src="docs/images/aod-footer-gone.png" width="200" alt="Grade AOD terminando no último cartão, sem rodapé">

</div>

## Recursos

- **Todos os pacotes premium desbloqueados:** todos os pacotes de visualizador (linhas, ondas, luzes, partículas), liberdade de cor e liberdade de AOD se comportam como comprados — sem compras, sem fluxo de desbloqueio.
- **Sem anúncios:** os carregadores de anúncios premiados e intersticiais são desativados na origem, então os fluxos de pacotes bloqueados e as transições nunca carregam ou mostram um anúncio.
- **Sem verificação de licença do Play:** a verificação de licença PairIP é neutralizada — sem travamentos, sem aviso de expiração.
- **Grade AOD limpa:** o item de rodapé "New AOD designs are in the works / Follow us / Connect with Us" nunca é criado, e o banner promocional de widgets é removido tanto da grade AOD quanto das configurações — a grade simplesmente termina no último cartão de design.
- **Configurações limpas:** as linhas "Check for Update" e "Contact Support" (e seus separadores) são ocultadas, e o rodapé é alargado para a largura total.
- **Identidade visual:** um crédito "Moded By Sandip Mod's" aparece sob *You have Unlimited Access* na aba Premium e no rodapé das configurações, e uma pílula branca de boas-vindas com o ícone do módulo aparece como um **Toast real do sistema na posição padrão inferior central** ~0,5 s após o início, deslizando em 450 ms e desaparecendo após ~3 s.
- **Atualização automática:** a cada abertura do app o módulo consulta o `Update.json` neste repositório e, quando há uma versão mais nova, mostra na hora um diálogo **Atualização disponível** no estilo YouTube — com fade/escala suave e botões em pílula que animam ao pressionar. *Atualizar* abre a página da versão; *Mais tarde* dispensa apenas para aquela sessão (volta a aparecer na próxima abertura enquanto a atualização estiver pendente). Silencioso quando offline.
- **Nada reempacotado:** os hooks são instalados no início do processo. O app de destino mantém a assinatura original, os dados e as atualizações da Play Store.

Cada hook carrega de forma independente: se um alvo mudar em uma atualização futura do app, esse recurso registra uma falha e os demais continuam funcionando.

Detalhes técnicos completos — tabela de hooks, notas de paridade smali, pipeline de build: [MODULE.md](MODULE.md) (em inglês).

## Instalação

1. Obtenha o APK em [Releases](https://github.com/sandip-mods/Muviz-Edge-VIP/releases) ou [baixe a v1.4 diretamente](https://github.com/sandip-mods/Muviz-Edge-VIP/releases/download/v1.4/MuvizEdgeVIP_v1.4.apk).
2. Ative-o no [Vector](https://github.com/JingMatrix/Vector) ou LSPosed com o **Muviz Edge** (`com.sparkine.muvizedge`) no escopo.
3. Force a parada do Muviz Edge e abra-o novamente.

Precisa de Android 12 ou mais recente (exigido pelo app de destino), root com **Magisk 24+ e Zygisk ativado** para o framework. O módulo em si não pede nenhuma permissão.

## Compatibilidade

| Muviz Edge | Módulo | Status |
|---|---|---|
| 2.1.6.0 (145) | 1.4 (build 5) | ✅ Funcionando — verificador de atualizações, diálogo instantâneo na abertura, botões animados |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Funcionando — remoção do rodapé adicionada |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Funcionando — ícone do launcher, toast inferior |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Funcionando — sem ícone, toast centralizado |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Substituído — defeito de tipo de retorno nos stubs |

Testado em um emulador Android 13 (x86_64) com Vector 2.2 (3120) e a build do Muviz Edge da Play Store. O Muviz Edge renomeia suas classes internas na maioria das atualizações — quando o módulo não encontra um alvo, desativa aquele recurso e registra, em vez de adivinhar.

## Como funciona

O módulo é uma implementação simples de `IXposedHookLoadPackage`. Em `handleLoadPackage`, ele filtra o processo principal de `com.sparkine.muvizedge` e instala:

- **4 hooks `XC_MethodReplacement` de retorno constante** — estado premium (`lh.c(String)` → `true`), carregador de anúncios premiados (`lu1.a(Context, hs0)` → `void`), carregador de anúncios intersticiais (`zs0.a(Context)` → `void`), verificação de licença PairIP (`LicenseClient.checkLicense` → `void`);
- **1 inversão de configuração remota** — a flag `show_widgets_banner` (`je0.a(String)`) é forçada para `false` antes de ler o valor enviado pelo servidor, então o item de banner do adaptador nunca é criado;
- **1 corte de adaptador** — o `getItemCount` da grade de designs AOD (`wx1.a()`) retorna `size + 1` em vez de `size + 2`, então o item de rodapé (tipo de view 2, `screen_list_footer`) nunca é vinculado;
- **3 hooks de view** — hooks *after* em `SettingsFragment.w(...)` e `ProFragment.H(...)` que ocultam linhas e injetam créditos, e um hook *after* em `HomeActivity.onCreate` para o toast de boas-vindas;
- **1 hook de verificação de atualizações** (novo na 1.4) — *after* em `HomeActivity.onCreate`: a cada abertura busca o `Update.json` e mostra o diálogo de atualização quando existe um `versionCode` maior.

O módulo apenas **referencia** a API do Xposed — a implementação real é fornecida pelo framework (a ponte legacy do Vector ou o LSPosed) em tempo de execução. Este é um requisito rígido do Vector: se as classes da API forem compiladas no dex do módulo, ele é rejeitado com *"The Xposed API classes are compiled into the module's APK"*.

[Arquitetura e tabela completa de hooks](MODULE.md#how-it-works) · [pipeline de build](MODULE.md#build) (em inglês)

## Limitações conhecidas

- **Alvos vinculados à versão:** os hooks referenciam nomes ofuscados (`lh.c`, `lu1.a`, `zs0.a`, `wx1.a`, `je0.a`). Uma atualização do Muviz Edge que os renomeia desativa os recursos afetados (cada falha é registrada individualmente) — o app nunca trava.
- **Toast de boas-vindas em Androids novos:** versões futuras do Android podem restringir view toasts pela política de toast do framework; isso esconderia apenas a pílula de boas-vindas — cosmético, todo o resto é afetado de forma nenhuma.
- **Somente inglês:** os textos do toast e dos créditos estão em inglês.
- Testado em um emulador; em um telefone físico você precisa ter Magisk + Zygisk + Vector/LSPosed instalados primeiro.

## Solução de problemas

| Problema | Tente |
|---|---|
| Nenhuma linha `[MuvizEdgeVIP]` no log do framework | Módulo não carregado: verifique se está ativado no gerenciador Vector/LSPosed com o Muviz Edge no escopo, então force a parada do app. |
| O log do gerenciador diz *"Cannot load module … Xposed API classes compiled into the APK"* | Você não está usando um APK oficial do Releases — recompile mantendo os stubs fora do dex. |
| O módulo carrega mas falta um recurso | Procure no log a linha `… hook ok` desse recurso; um hook com falha registra sua pilha e os demais ainda são aplicados. |
| O módulo carrega, o app parece sem alterações | Os hooks se anexam ao início do processo: force a parada do Muviz Edge (não apenas minimize) ou reinicie. |

Local do log do framework (Vector): `/data/adb/lspd/log/modules_*.log`.

## Créditos e licença

Construído com [Vector](https://github.com/JingMatrix/Vector) (JingMatrix) como framework de hooks, [apktool](https://apktool.org) e [jadx](https://github.com/skylot/jadx) para análise, e a superfície de API do [libxposed](https://github.com/libxposed/api).

Muviz Edge é © de seu desenvolvedor (Sparkine). Este projeto não é afiliado ao desenvolvedor. Fornecido **apenas para uso pessoal e educativo** — nenhum APK da Play Store é redistribuído aqui; o módulo inclui apenas hooks.
