# Concedere il permesso di mirroring via ADB

*Altre lingue: [English](Grant-Mirror-Permission-via-ADB) | [繁體中文](使用-ADB-授予鏡像權限) | [Português (Brasil)](Conceder-Permissão-de-Espelhamento-via-ADB) | [Español](Conceder-Permiso-de-Duplicación-por-ADB) | [Deutsch](Spiegelungsberechtigung-per-ADB-erteilen) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Türkçe](ADB-ile-Yansıtma-İzni-Verme) | [العربية](منح-إذن-النسخ-المطابق-عبر-ADB) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [Versione web di questa guida](https://screenonauto.lzn.idv.tw/docs/it/grant-mirror-permission-via-adb/)*

Per impostazione predefinita, Android mostra una finestra di autorizzazione a ogni avvio del mirroring.
Puoi pre-concedere l'autorizzazione di **cattura schermo (MediaProjection)** con ADB, così la finestra non comparirà più.

È anche indispensabile per **Esegui il mirroring solo di questa app** (Android 15+), che senza questa autorizzazione non funziona.

Con Shizuku o root, l'opzione [**Non chiedere all'avvio del mirroring**](https://screenonauto.lzn.idv.tw/docs/it/settings/#root_skip_consent) fa la stessa cosa senza computer.

## Prerequisiti

- [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) installato sul computer
- Debug USB attivo sul telefono (**Impostazioni → Opzioni sviluppatore → Debug USB**)
- Telefono collegato via USB (o ADB via Wi-Fi)

## Passaggi

1. Apri un terminale (Prompt dei comandi / PowerShell su Windows).

2. Verifica che ADB veda il dispositivo:

   ```
   adb devices
   ```

   Il dispositivo deve comparire come `device` (non `unauthorized`).

3. Concedi l'autorizzazione:

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

4. Avvia ScreenOnAuto e il mirroring — la finestra di autorizzazione non dovrebbe più comparire.

## Revocare l'autorizzazione

Per ripristinare il comportamento predefinito (finestra a ogni avvio):

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Risoluzione dei problemi

- **`error: device unauthorized`** — Cerca sul telefono la finestra «Consentire il debug USB?» e tocca **Consenti**.
- **La finestra compare ancora** — Forza l'arresto di ScreenOnAuto e riaprilo. Se persiste, revoca e ri-concedi con i comandi sopra.
- **App reinstallata (o passaggio tra canale Play e sideload)** — la disinstallazione cancella la concessione; riesegui il comando dopo la reinstallazione.
- **L'autorizzazione si azzera al riavvio** — Su alcune ROM (per es. MIUI/HyperOS) le concessioni `appops` non sopravvivono al riavvio. Riesegui il comando dopo ogni riavvio; ADB via Wi-Fi (debug wireless) ti evita di collegare il cavo ogni volta, ma non impedisce l'azzeramento.
