# Conceder Permiso de Duplicación por ADB

*Otros idiomas: [English](Grant-Mirror-Permission-via-ADB) | [繁體中文](使用-ADB-授予鏡像權限) | [Português (Brasil)](Conceder-Permissão-de-Espelhamento-via-ADB) | [Deutsch](Spiegelungsberechtigung-per-ADB-erteilen) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Italiano](Concedere-il-permesso-di-mirroring-via-ADB) | [Türkçe](ADB-ile-Yansıtma-İzni-Verme) | [العربية](منح-إذن-النسخ-المطابق-عبر-ADB) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [Versión web de esta guía](https://screenonauto.lzn.idv.tw/docs/es/grant-mirror-permission-via-adb/)*

Por defecto, Android muestra un diálogo de permiso cada vez que ScreenOnAuto inicia la
duplicación de pantalla. Puedes conceder por adelantado el permiso de **Captura de
pantalla (MediaProjection)** vía ADB para que el diálogo no vuelva a aparecer.

También es imprescindible para **Duplicar solo esta app** (Android 15+), que no funciona sin él.

Con Shizuku o root, el interruptor [**No preguntar al iniciar la duplicación**](https://screenonauto.lzn.idv.tw/docs/es/settings/#root_skip_consent) hace lo mismo sin ordenador.

## Requisitos previos

- [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) instalado en el ordenador
- Depuración USB activada en el teléfono (**Ajustes → Opciones de desarrollador → Depuración USB**)
- Teléfono conectado por USB (o ADB por Wi-Fi)

## Pasos

1. Abre una terminal (Símbolo del sistema / PowerShell en Windows).

2. Comprueba que ADB detecta el dispositivo:

   ```
   adb devices
   ```

   El dispositivo debe aparecer como `device` (no `unauthorized`).

3. Concede el permiso:

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

4. Abre ScreenOnAuto e inicia la duplicación — el diálogo de permiso ya no debería aparecer.

## Revocar el permiso

Para restaurar el comportamiento predeterminado (diálogo en cada inicio):

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Solución de problemas

- **`error: device unauthorized`** — Busca el diálogo "¿Permitir depuración USB?" en el teléfono y pulsa **Permitir**.
- **El diálogo sigue apareciendo** — Fuerza el cierre de ScreenOnAuto y vuelve a abrirla. Si persiste, revoca y vuelve a conceder con los comandos de arriba.
- **Reinstalaste la app (o cambiaste entre los canales Play y sideload)** — desinstalar borra la concesión; vuelve a ejecutar el comando tras reinstalar.
- **El permiso se pierde al reiniciar** — En algunas ROMs (p. ej. MIUI/HyperOS), las concesiones de `appops` no sobreviven al reinicio. Vuelve a ejecutar el comando tras cada reinicio; ADB por Wi-Fi (depuración inalámbrica) te ahorra conectar el cable cada vez, pero no evita que el permiso se pierda.
