# ADB ile Yansıtma İzni Verme

*Diğer diller: [English](Grant-Mirror-Permission-via-ADB) | [繁體中文](使用-ADB-授予鏡像權限) | [Português (Brasil)](Conceder-Permissão-de-Espelhamento-via-ADB) | [Español](Conceder-Permiso-de-Duplicación-por-ADB) | [Deutsch](Spiegelungsberechtigung-per-ADB-erteilen) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Italiano](Concedere-il-permesso-di-mirroring-via-ADB) | [العربية](منح-إذن-النسخ-المطابق-عبر-ADB) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [Bu kılavuzun web sürümü](https://screenonauto.lzn.idv.tw/docs/tr/grant-mirror-permission-via-adb/)*

Android, varsayılan olarak ScreenOnAuto ekran yansıtmayı her başlattığında bir izin penceresi gösterir.
**Ekran Kaydı (MediaProjection)** iznini ADB ile önceden vererek pencerenin bir daha hiç görünmemesini sağlayabilirsiniz.

Bu izin, **Yalnızca bu uygulamayı yansıt** (Android 15+) özelliği için de gereklidir; izin olmadan özellik çalışmaz.

Shizuku veya root varsa [**Yansıtma başlarken sorma**](https://screenonauto.lzn.idv.tw/docs/tr/settings/#root_skip_consent) seçeneği aynı işi bilgisayar olmadan yapar.

## Ön Koşullar

- Bilgisayarınızda [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) kurulu
- Telefonda USB hata ayıklama etkin (**Ayarlar → Geliştirici seçenekleri → USB hata ayıklama**)
- Telefon USB ile bağlı (veya Wi-Fi üzerinden ADB)

## Adımlar

1. Bir terminal açın (Windows'ta Komut İstemi / PowerShell).

2. ADB'nin cihazınızı gördüğünü doğrulayın:

   ```
   adb devices
   ```

   Cihazınız `device` olarak görünmelidir (`unauthorized` değil).

3. İzni verin:

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

4. ScreenOnAuto'yu başlatın ve yansıtmayı başlatın — izin penceresi artık görünmemelidir.

## İzni Geri Alma

Varsayılan davranışa (her seferinde pencere gösterilmesine) dönmek için:

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Sorun Giderme

- **`error: device unauthorized`** — Telefonunuzda "USB hata ayıklamaya izin verilsin mi?" penceresini bulun ve **İzin ver**'e dokunun.
- **Pencere hâlâ görünüyor** — ScreenOnAuto'yu zorla durdurun ve yeniden başlatın. Sorun sürerse yukarıdaki komutlarla izni geri alıp yeniden verin.
- **Uygulamayı yeniden yüklediniz (veya Play ile elle yükleme kanalları arasında geçiş yaptınız)** — kaldırma işlemi izni siler; yeniden yükledikten sonra izin komutunu tekrar çalıştırın.
- **İzin yeniden başlatmada sıfırlanıyor** — Bazı ROM'larda (ör. MIUI/HyperOS) `appops` izinleri yeniden başlatmayı atlatamaz. Her yeniden başlatmadan sonra komutu tekrar çalıştırın; Wi-Fi üzerinden ADB (kablosuz hata ayıklama) her seferinde kablo takma zahmetini ortadan kaldırır, ancak iznin sıfırlanmasını engellemez.
