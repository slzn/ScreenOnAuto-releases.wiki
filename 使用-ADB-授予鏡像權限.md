# 使用 ADB 授予鏡像權限

預設情況下，每次 ScreenOnAuto 開始螢幕鏡像時，Android 都會顯示權限確認對話框。
透過 ADB 預先授予**螢幕擷取（MediaProjection）**權限，可讓此對話框不再出現。

> [!NOTE]
> 已在 Android 7.0–13 上測試。ScreenOnAuto 不支援 Android 14 及以上版本。

## 前置需求

- 在電腦上安裝 [ADB（Android Debug Bridge）](https://developer.android.com/tools/releases/platform-tools)
- 在手機上啟用 USB 偵錯（**設定 → 開發人員選項 → USB 偵錯**）
- 透過 USB 連接手機與電腦（或使用 Wi-Fi ADB）

## 操作步驟

1. 開啟終端機（Windows 請使用命令提示字元或 PowerShell）。

2. 確認 ADB 可偵測到您的裝置：

   ```
   adb devices
   ```

   裝置狀態應顯示 `device`（而非 `unauthorized`）。

3. 執行指令授予權限。

   > [!IMPORTANT]
   > Package 名稱會依您的 ScreenOnAuto 下載來源而不同，請使用對應您版本的指令：

   **GitHub 版本**（從 Releases 下載，透過 KingInstaller 安裝——package 為 `com.lzn.screenonauto`）：

   ```
   adb shell appops set com.lzn.screenonauto android:project_media allow
   ```

   **Google Play beta 版本**（透過內部測試／beta 測試方案加入——package 為 `idv.lzn.screenonauto`）：

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

   > 不確定自己裝的是哪一個？執行 `adb shell pm list packages | grep screenonauto`——`com.lzn.screenonauto` 是 GitHub 版，`idv.lzn.screenonauto` 是 Play 版。

4. 啟動 ScreenOnAuto 並開始鏡像——系統應不再顯示權限確認對話框。

## 撤銷權限

若要恢復預設行為（每次啟動時顯示對話框），請使用對應您版本的 package 名稱：

**GitHub 版本：**

```
adb shell appops set com.lzn.screenonauto android:project_media default
```

**Google Play beta 版本：**

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## 疑難排解

- **`error: device unauthorized`** — 請查看手機上「允許 USB 偵錯？」的對話框並點選**允許**。
- **對話框仍然出現** — 請強制停止 ScreenOnAuto 後重新啟動。若問題持續，先撤銷再重新授予權限。
- **重新開機後權限被重置** — 部分 ROM（如 MIUI / HyperOS）重新開機後不保留 `appops` 授權。請在每次重新開機後重新執行指令，或考慮使用 Wi-Fi ADB。
