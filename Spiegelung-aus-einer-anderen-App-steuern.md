# Spiegelung aus einer anderen App steuern

*Andere Sprachen: [English](Control-Mirroring-from-Another-App) | [繁體中文](從其他應用程式控制鏡像) | [Português (Brasil)](Controlar-o-Espelhamento-a-partir-de-Outro-App) | [Español](Controlar-la-Duplicación-desde-Otra-App) | [Français](Contrôler-la-duplication-depuis-une-autre-application) | [Italiano](Controllare-il-mirroring-da-altre-app) | [Türkçe](Yansıtmayı-Başka-Bir-Uygulamadan-Kontrol-Etme) | [العربية](التحكم-في-النسخ-المطابق-من-تطبيق-آخر) | [한국어](다른-앱에서-미러링-제어)*

Seit **v1.8.4** nimmt ScreenOnAuto drei Intents entgegen, die die Spiegelung starten,
stoppen oder umschalten. Alles, was einen Intent senden kann — eine Automatisierungs-App,
eine Verknüpfung auf dem Startbildschirm, ein Skript über ADB, eine eigene App — kann die
Spiegelung damit steuern, sodass sie zusammen mit dem Rest Ihrer Fahrroutine anläuft statt
von Hand.

## Die drei Aktionen

| Aktion | Wirkung |
|---|---|
| `idv.lzn.screenonauto.action.START_MIRROR` | Startet die Spiegelung. Tut nichts, wenn sie bereits läuft. |
| `idv.lzn.screenonauto.action.STOP_MIRROR` | Stoppt die Spiegelung. Tut nichts, wenn sie nicht läuft. |
| `idv.lzn.screenonauto.action.TOGGLE_MIRROR` | Stoppt sie, wenn sie läuft, startet sie andernfalls. |

Eine Aktion zu wiederholen ist immer unbedenklich. Ein Start an eine bereits laufende
Spiegelung wird ignoriert, statt die Sitzung abzubauen und neu aufzusetzen — etwas, das bei
jeder Bluetooth-Verbindung auslöst, unterbricht also keine Spiegelung, die schon steht.

## In einer Automatisierungs-App

Die meisten Automatisierungs-Apps bieten dieselben Bausteine unter eigenen Bezeichnungen an,
üblicherweise eine Aktion „Intent senden“ mit Feldern in etwa so:

| Feld | Wert |
|---|---|
| Action | eine der drei Aktionen oben |
| Package | `idv.lzn.screenonauto` |
| Class | `idv.lzn.screenonauto.MirrorControlActivity` (oder `…MirrorControlReceiver` für einen Broadcast) |
| Target | Activity (oder Broadcast) |

Nehmen Sie Activity, sofern nichts dagegenspricht — die beiden folgenden Abschnitte erklären
den Unterschied und warum man sich auf einen Broadcast zum *Starten* nicht verlassen kann. So
oder so ist das Feld **Class** nicht optional: Bleibt es leer, kommt der Broadcast gar nicht
erst an.

Wenn etwas nicht funktioniert, probieren Sie zuerst den passenden ADB-Befehl weiter unten. Er
zeigt, ob das Problem am Intent liegt oder an der App, die ihn sendet.

## Eine Activity starten (empfohlen)

Senden Sie die Aktion als **Activity** an `idv.lzn.screenonauto/.MirrorControlActivity`:

```
adb shell am start -a idv.lzn.screenonauto.action.START_MIRROR \
  -n idv.lzn.screenonauto/.MirrorControlActivity
```

Von ScreenOnAuto ist dabei nichts zu sehen, und in „Zuletzt verwendet“ bleibt nichts zurück.
Sie können den Start auch senden, *bevor* Sie am Auto sind — die Spiegelung wartet und greift
von selbst, sobald der Fahrzeugbildschirm da ist.

> [!NOTE]
> Android fragt beim Start der Spiegelung weiterhin nach der Bildschirmaufnahme-Berechtigung.
> Damit es wirklich ohne Handgriff läuft, erteilen Sie sie einmal vorab per ADB — siehe
> [Spiegelungsberechtigung per ADB erteilen](Spiegelungsberechtigung-per-ADB-erteilen).

## Einen Broadcast senden

Dieselben drei Aktionen funktionieren auch als **Broadcast**, gesendet an
`idv.lzn.screenonauto/.MirrorControlReceiver`:

```
adb shell am broadcast -a idv.lzn.screenonauto.action.STOP_MIRROR \
  -n idv.lzn.screenonauto/.MirrorControlReceiver
```

Ein so gesendeter **Stopp** ist völlig unsichtbar — kein Fenster, kein Flackern.

Die Komponente zu benennen ist nicht optional. Das heutige Android stellt einer App keinen
Broadcast zu, wenn der Absender nicht sagt, für welche Komponente er gedacht ist. Ein
Broadcast, der nur die Aktion trägt, wird verworfen, und es passiert schlicht nichts — ohne
Fehlermeldung irgendwo.

> [!WARNING]
> Ein als Broadcast gesendeter **Start** ist unzuverlässig, und wenn er scheitert, scheitert
> er lautlos. Zwei Dinge müssen vorher erlaubt sein, und beide sind auf vielen Telefonen
> standardmäßig aus:
>
> - **Autostart.** Viele Telefone bringen eine Energieverwaltung mit, die verhindert, dass
>   eine App überhaupt von einem Broadcast geweckt wird. Suchen Sie in den Akku- oder
>   Telefonmanager-Einstellungen nach einer Autostart-Verwaltung und erlauben Sie
>   ScreenOnAuto dort. Das Telefon rät Ihnen möglicherweise davon ab.
> - **Über anderen Apps anzeigen.** Erteilen Sie das ScreenOnAuto in den App-Einstellungen
>   von Android.
>
> Wenn Sie nur den Start brauchen, nehmen Sie die Activity oben — sie braucht nichts davon.

## Fehlerbehebung

- **Es passiert überhaupt nichts** — prüfen Sie, ob die Komponente benannt ist. Ein Broadcast
  ohne sie wird verworfen, bevor ScreenOnAuto überhaupt ins Spiel kommt.
- **Stoppen geht, Starten tut nichts** — Sie senden einen Broadcast, und eine der beiden
  Berechtigungen aus dem Hinweis oben fehlt. Senden Sie stattdessen an die Activity.
- **Der Berechtigungsdialog erscheint jedes Mal** — so vorgesehen, sofern Sie ihn nicht vorab
  per [ADB](Spiegelungsberechtigung-per-ADB-erteilen) erteilen.
- **Starten tut nichts, während die Spiegelung schon läuft** — ebenfalls so vorgesehen, siehe oben.
