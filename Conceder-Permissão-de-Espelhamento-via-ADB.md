# Conceder Permissão de Espelhamento via ADB

*Outros idiomas: [English](Grant-Mirror-Permission-via-ADB) | [繁體中文](使用-ADB-授予鏡像權限) | [Español](Conceder-Permiso-de-Duplicación-por-ADB) | [Deutsch](Spiegelungsberechtigung-per-ADB-erteilen) | [Français](Accorder-la-permission-de-duplication-via-ADB) | [Italiano](Concedere-il-permesso-di-mirroring-via-ADB) | [Türkçe](ADB-ile-Yansıtma-İzni-Verme) | [العربية](منح-إذن-النسخ-المطابق-عبر-ADB) | [한국어](ADB로-미러링-권한-부여) | [Русский](Выдача-разрешения-на-дублирование-через-ADB) | [Tiếng Việt](Cấp-quyền-phản-chiếu-qua-ADB) | [Bahasa Indonesia](Berikan-Izin-Pencerminan-melalui-ADB) | [日本語](ADB-でミラーリング権限を付与) | [ไทย](ให้สิทธิ์สะท้อนหน้าจอผ่าน-ADB)*

*🌐 [Versão web deste guia](https://screenonauto.lzn.idv.tw/docs/pt-BR/grant-mirror-permission-via-adb/)*

Por padrão, o Android mostra um diálogo de permissão toda vez que o ScreenOnAuto inicia
o espelhamento de tela. Você pode conceder previamente a permissão de **Captura de tela
(MediaProjection)** via ADB para que o diálogo nunca mais apareça.

Ela também é obrigatória para **Espelhar apenas este app** (Android 15+), que não funciona sem ela.

Com Shizuku ou root, a opção [**Não perguntar ao iniciar o espelhamento**](https://screenonauto.lzn.idv.tw/docs/pt-BR/settings/#root_skip_consent) faz o mesmo sem computador.

## Pré-requisitos

- [ADB (Android Debug Bridge)](https://developer.android.com/tools/releases/platform-tools) instalado no computador
- Depuração USB ativada no celular (**Configurações → Opções do desenvolvedor → Depuração USB**)
- Celular conectado por USB (ou ADB por Wi-Fi)

## Passos

1. Abra um terminal (Prompt de Comando / PowerShell no Windows).

2. Confirme que o ADB enxerga o dispositivo:

   ```
   adb devices
   ```

   O dispositivo deve aparecer como `device` (não `unauthorized`).

3. Conceda a permissão:

   ```
   adb shell appops set idv.lzn.screenonauto android:project_media allow
   ```

4. Abra o ScreenOnAuto e inicie o espelhamento — o diálogo de permissão não deve mais aparecer.

## Revogar a permissão

Para restaurar o comportamento padrão (diálogo a cada início):

```
adb shell appops set idv.lzn.screenonauto android:project_media default
```

## Solução de problemas

- **`error: device unauthorized`** — Procure o diálogo "Permitir depuração USB?" no celular e toque em **Permitir**.
- **O diálogo continua aparecendo** — Force o encerramento do ScreenOnAuto e abra de novo. Se persistir, revogue e conceda novamente com os comandos acima.
- **Reinstalou o app (ou trocou entre os canais Play e sideload)** — desinstalar apaga a concessão; execute o comando de novo depois de reinstalar.
- **A permissão some após reiniciar** — Em algumas ROMs (ex.: MIUI/HyperOS), concessões via `appops` não sobrevivem à reinicialização. Execute o comando de novo após cada reinício; o ADB por Wi-Fi (depuração sem fio) poupa você de conectar o cabo toda vez, mas não impede que a permissão seja apagada.
