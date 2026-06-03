# Grant Mirror Permission via ADB

By default, Android displays a permission dialog every time ScreenOnAuto starts screen mirroring.
You can pre-grant the **Screen Capture (MediaProjection)** permission with ADB so the dialog never appears again.

> [!NOTE]
> Tested on Android 7.0–13. Android 14 and above are not supported by ScreenOnAuto.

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

3. Grant the permission.

   > [!IMPORTANT]
   > The package name differs depending on where you installed ScreenOnAuto from. Use the command that matches your version:

   **GitHub version** (downloaded from Releases, installed via KingInstaller — package `com.lzn.screenonauto`):

   ```
   adb shell appops set com.lzn.screenonauto android:project_media allow
   ```

   **Google Play beta version** (joined via the internal/beta testing track — package `idv.lzn.screenonauto`):

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

   > Not sure which one you have? Run `adb shell pm list packages | grep screenonauto` — `com.lzn.screenonauto` is the GitHub build, `idv.lzn.screenonauto` is the Play build.

4. Launch ScreenOnAuto and start mirroring — the permission dialog should no longer appear.

## Revoking the Permission

To restore the default behavior (dialog shown each time), use the package name matching your version:

**GitHub version:**

```
adb shell appops set com.lzn.screenonauto android:project_media default
```

**Google Play beta version:**

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Troubleshooting

- **`error: device unauthorized`** — Look for the "Allow USB debugging?" dialog on your phone and tap **Allow**.
- **Dialog still appears** — Force-stop ScreenOnAuto and relaunch. If it persists, revoke and re-grant using the commands above.
- **Permission resets after reboot** — On some ROMs (e.g. MIUI/HyperOS), `appops` grants don't survive reboots. Re-run the command after each restart, or use ADB over Wi-Fi.
