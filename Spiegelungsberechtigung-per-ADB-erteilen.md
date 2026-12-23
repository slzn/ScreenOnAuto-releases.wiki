# Spiegelungsberechtigung per ADB erteilen

*Andere Sprachen: [English](Grant-Mirror-Permission-via-ADB) | [繁體中文](使用-ADB-授予鏡像權限) | [Português (Brasil)](Conceder-Permissão-de-Espelhamento-via-ADB) | [Español](Conceder-Permiso-de-Duplicación-por-ADB) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Italiano](Concedere-il-permesso-di-mirroring-via-ADB) | [Türkçe](ADB-ile-Yansıtma-İzni-Verme) | [العربية](منح-إذن-النسخ-المطابق-عبر-ADB) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [Webversion dieser Anleitung](https://screenonauto.lzn.idv.tw/docs/de/grant-mirror-permission-via-adb/)*

Standardmäßig zeigt Android bei jedem Start der Bildschirmspiegelung von ScreenOnAuto
einen Berechtigungsdialog. Du kannst die Berechtigung **Bildschirmaufnahme
(MediaProjection)** per ADB vorab erteilen, sodass der Dialog nie wieder erscheint.

Sie ist außerdem Voraussetzung für **Nur diese App spiegeln** (Android 15+), das ohne sie nicht funktioniert.

Mit Shizuku oder Root erreichst du dasselbe ohne Computer über den Schalter [**Beim Start der Spiegelung nicht fragen**](https://screenonauto.lzn.idv.tw/docs/de/settings/#root_skip_consent).

## Voraussetzungen

- [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) auf dem Computer installiert
- USB-Debugging auf dem Telefon aktiviert (**Einstellungen → Entwickleroptionen → USB-Debugging**)
- Telefon per USB verbunden (oder ADB über WLAN)

## Schritte

1. Öffne ein Terminal (unter Windows: Eingabeaufforderung / PowerShell).

2. Prüfe, ob ADB dein Gerät sieht:

   ```
   adb devices
   ```

   Dein Gerät sollte als `device` erscheinen (nicht `unauthorized`).

3. Erteile die Berechtigung:

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

4. Starte ScreenOnAuto und beginne die Spiegelung – der Berechtigungsdialog sollte nicht mehr erscheinen.

## Berechtigung widerrufen

Um das Standardverhalten wiederherzustellen (Dialog bei jedem Start):

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Fehlerbehebung

- **`error: device unauthorized`** – Suche auf dem Telefon den Dialog „USB-Debugging zulassen?" und tippe auf **Zulassen**.
- **Der Dialog erscheint weiterhin** – Beende ScreenOnAuto zwangsweise und starte es neu. Hilft das nicht, widerrufe die Berechtigung und erteile sie mit den obigen Befehlen erneut.
- **App neu installiert (oder zwischen Play- und Sideload-Kanal gewechselt)** – Deinstallieren löscht die erteilte Berechtigung; führe den Befehl nach der Neuinstallation erneut aus.
- **Berechtigung nach Neustart weg** – Auf manchen ROMs (z. B. MIUI/HyperOS) überleben `appops`-Erteilungen keinen Neustart. Führe den Befehl nach jedem Neustart erneut aus; ADB über WLAN (Wireless Debugging) erspart dir dabei das Kabel, verhindert das Zurücksetzen aber nicht.
