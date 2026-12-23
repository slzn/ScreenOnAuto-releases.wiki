# Grant Mirror Permission via ADB

*Other languages: [繁體中文](使用-ADB-授予鏡像權限) | [Português (Brasil)](Conceder-Permissão-de-Espelhamento-via-ADB) | [Español](Conceder-Permiso-de-Duplicación-por-ADB) | [Deutsch](Spiegelungsberechtigung-per-ADB-erteilen) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Italiano](Concedere-il-permesso-di-mirroring-via-ADB) | [Türkçe](ADB-ile-Yansıtma-İzni-Verme) | [العربية](منح-إذن-النسخ-المطابق-عبر-ADB) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [Web version of this guide](https://screenonauto.lzn.idv.tw/docs/en/grant-mirror-permission-via-adb/)*

By default, Android displays a permission dialog every time ScreenOnAuto starts screen mirroring.
You can pre-grant the **Screen Capture (MediaProjection)** permission with ADB so the dialog never appears again.

It is also required for **Mirror only this app** (Android 15+), which does not work without it.

With Shizuku or root, the [**Don't ask when mirroring starts**](https://screenonauto.lzn.idv.tw/docs/en/settings/#root_skip_consent) switch does the same without a computer.

## Prerequisites

- [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) installed on your computer
- USB debugging enabled on your phone (**Settings → Developer options → USB debugging**)
- Phone connected via USB (or ADB over Wi-Fi)

## Steps

1. Open a terminal (Command Prompt / PowerShell on Windows).

2. Verify ADB can see your device:

   ```
   adb devices
   ```

   Your device should appear as `device` (not `unauthorized`).

3. Grant the permission:

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

4. Launch ScreenOnAuto and start mirroring — the permission dialog should no longer appear.

## Revoking the Permission

To restore the default behavior (dialog shown each time):

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Troubleshooting

- **`error: device unauthorized`** — Look for the "Allow USB debugging?" dialog on your phone and tap **Allow**.
- **Dialog still appears** — Force-stop ScreenOnAuto and relaunch. If it persists, revoke and re-grant using the commands above.
- **Reinstalled the app (or switched between the Play and sideload channels)** — uninstalling clears the grant; re-run the grant command after reinstalling.
- **Permission resets after reboot** — On some ROMs (e.g. MIUI/HyperOS), `appops` grants don't survive reboots. Re-run the command after each restart; ADB over Wi-Fi (wireless debugging) saves you plugging in a cable each time, but does not stop the reset.
