# Instalar mediante el programa de pruebas de Google Play

*Otros idiomas: [English](Install-via-the-Google-Play-Testing-Program) | [繁體中文](透過-Google-Play-測試計畫安裝) | [Português (Brasil)](Instalar-pelo-programa-de-testes-do-Google-Play) | [Deutsch](Über-das-Google-Play-Testprogramm-installieren) | [Français](Installer-via-le-programme-de-test-Google-Play) | [Italiano](Installare-tramite-il-programma-di-test-di-Google-Play) | [Türkçe](Google-Play-Test-Programı-Üzerinden-Yükleme) | [العربية](التثبيت-عبر-برنامج-اختبار-Google-Play) | [한국어](Google-Play-테스트-프로그램으로-설치) | [Русский](Установка-через-программу-тестирования-Google-Play) | [Tiếng Việt](Cài-đặt-qua-chương-trình-thử-nghiệm-Google-Play) | [Bahasa Indonesia](Instal-melalui-Program-Pengujian-Google-Play) | [日本語](Google-Play-テストプログラムでインストール) | [ไทย](ติดตั้งผ่านโปรแกรมทดสอบของ-Google-Play)*

*🌐 [Versión web de esta guía](https://screenonauto.lzn.idv.tw/docs/es/join-the-beta-test/)*

Instala ScreenOnAuto mediante la lista de probadores beta de Google Play — **la forma recomendada en cualquier versión de Android**, y la única en Android 14 o superior sin un adaptador AAWireless.

> [!NOTE]
> Esto instala la **app ScreenOnAuto completa y oficial**. La lista de probadores
> beta de Google es simplemente el medio de distribución para instalarla (y lo que
> permite que funcione correctamente con Android Auto) — **no** es una versión de
> prueba ni inacabada.

## Cómo funciona

- Las inscripciones funcionan por **rondas de 30 minutos**, cada una con un número limitado de plazas. La página de inscripción muestra una cuenta atrás en directo.
- Cuando se cierran las inscripciones de una ronda, se actualiza la lista de testers en Google Play. Unos minutos después, quienes consiguieron plaza tienen una **ventana de 25 minutos** para instalar.
- **No hay lista de espera**: si una ronda se llena, prueba en la siguiente.
- **No se envía ningún correo**: todo ocurre en la página de inscripción.

## Cómo unirse

1. En tu teléfono, abre la página de inscripción e **inicia sesión con la cuenta de Google que usa Play Store en tu teléfono**; la app solo es visible para esa cuenta:

   🟢 **[Abrir la página de inscripción](https://screenonauto.lzn.idv.tw/join/?lang=es)**
2. Pulsa **Inscribirme en esta ronda**. La página hace una cuenta atrás hasta tu ventana de instalación; déjala abierta, los botones de instalación aparecerán en ella automáticamente.
3. Cuando se abra tu ventana, pulsa **Hacerme tester** y acepta la invitación. La página mostrará entonces un enlace de descarga: púlsalo e instala **ScreenOnAuto** como de costumbre. Si Play Store no muestra la app, consulta **Si Play Store no muestra la app** más abajo.
4. **Tras instalar**, abre **Android Auto → Personalizar menú de aplicaciones** y confirma que aparecen las **dos** entradas de ScreenOnAuto (pantalla completa y Legacy). Una tercera entrada, **Controlador multimedia**, solo aparece en versiones antiguas de Android Auto; en las recientes no aparece por diseño, y eso es normal. Consulta [Verificar en Android Auto](https://github.com/slzn/ScreenOnAuto-releases/blob/main/.github/README.es.md#verificar-en-android-auto) para la lista completa y qué hacer si falta alguna de las dos.
5. Todo listo — consulta **[Cómo Usar](Cómo-Usar)** para iniciar la duplicación en el coche.

### Si Play Store no muestra la app

1. Cierra Play Store y vuelve a pulsar el enlace de descarga; la app suele aparecer tras unos cuantos intentos.
2. ¿Sigue sin aparecer? Play Store puede tardar de 5 a 10 minutos en activarte. Espera unos minutos (dentro de tu ventana) y vuelve a intentarlo.
3. ¿Todavía nada? En los últimos 5 minutos de tu ventana, pulsa **Ampliar hasta las …** en la página de inscripción para mantener tu ventana abierta una ronda más. Puedes ampliarla en cada ronda.

Una vez instalada, sigue con el paso 4 de arriba.

## Bueno saber

- **¿Te perdiste tu ventana?** Inscríbete en otra ronda; no hay límite.
- **Cuando termina tu ventana**, la app instalada sigue funcionando con normalidad.
- **Actualizaciones:** cuando termina tu ventana, Play Store deja de ofrecerte actualizaciones. Para actualizar, inscríbete en otra ronda y vuelve a pulsar **Hacerme tester** durante tu ventana y luego el enlace de descarga: la página de Play Store mostrará **Actualizar** en lugar de **Instalar**.
- **Tu dirección de correo** solo se usa para añadirte a la lista de testers de tu ronda, y se borra en cuanto termina la ventana de instalación de esa ronda.
- Encontrarás más respuestas en las preguntas frecuentes de la [página de inscripción](https://screenonauto.lzn.idv.tw/join/?lang=es).

## Notas

- **Google Play es la forma recomendada.** Otras formas que también pueden funcionar: sideload con KingInstaller en Android 13 o inferior, o instalar el APK directamente con un adaptador AAWireless (consulta la [README](https://github.com/slzn/ScreenOnAuto-releases/blob/main/.github/README.es.md#instalación)).
- Una versión instalada desde Play y un APK por sideload usan **certificados de firma
  distintos**, así que no pueden actualizarse entre sí en el mismo dispositivo. Para
  cambiar de canal, desinstala primero la existente.
