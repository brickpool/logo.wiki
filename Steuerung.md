# LOGO! Bewässerungssteuerung

Kernstück der vollautomatische Bewässerungsanlage ist die _LOGO!_ **0B6A** Steuerung Typ **12/24 RC** mit angeschlossenem Textdisplay _LOGO!_ **TD** von der Firma _Siemens_.

* * *

## Sicherheitshinweise

Die Bewässerungssteuerung sollte im regengeschützten Innenbereich und ausschließlich zur Steuerung von handelsüblichen 24 V (AC) Ventilen genutzt werden. Der Stromverbrauch pro Kanal sollte dauerhauft 600 mA nicht übersteigen (ein HUNTER Bewässerungsventil Typ PGV-100-mmB hat ein Einschaltstrom von 370 mA und ein Haltestrom 210 mA).

>Die Bewässerungssteuerung sollte ausschließlich mit einem eigenen 24 V DC-Netzteil betrieben werden.

* * *

## Empfohlene Zubehörteile

- Netzteil 12/24 V DC (z.B. Mean Well HDR-15-24)
- Klingeltrafo 24 V AC, 15 VA (z.B. Vemer VN313300 Trafo TMD 15/24)
- Magnetventil 24 V AC (z.B. Hunter PGV-100-mmB)
- Ventilbox (z.B. Gardena 1255-20)
- Bodenfeuchtesensor (z.B. Gardena 1188-20)
- Regensensor (z.B. Rain Bird RSD-BEx)
- Temperatursensor (z.B. PT100 mit RTD-PT100 Messumformer 24V DC, In -50..100°C, Out 0..10V)
- Verbindungskabel (z.B. Fernmelde-Erdkabel A-2YF(L)2Y 4x2x0,8)

* * *

## Funktion

### Tastenfeld der Hauptebene

- `ESC` - **Time-Taste** zum Einstellern von Datum und Uhrzeit und der Bewässerungszeiten
- `F1` - **Man.-Taste** zum Manuelles Öffnen / Schließen einzelner Kanäle
- `F2` - **%Run-Time-Taste** zum Aufrufen der %Run-Time-Funktion
- `F3` - **Rain Off-Taste** für die Auswahl einer Beregnungspause

### Tastenfeld der zweiten Ebene

- `F1`/`[<]` - **Links-Taste** für die Auswahl der Eingabedaten (Links)
- `F2`/`[>]` - **Rechts-Taste** für die Auswahl der Eingabedaten (Rechts)
- `F3`/`[x]` - **Abbruch-Taste** zum Abbruch der Eingabe bzw. Zurück
- `F4`/`[+]` - **OK-Taste** zum Übernehmen der eingestellten Werte

* * *

## Bedienung

### Manuelle Bewässerung (**Man.** Taste)

Die manuelle Bewässerungsdauer kann zwischen 0 bis 59 min. eingestellt werden. Bereits geöffnete Kanäle werden mittels Pfeilen angezeigt. Durch Drücken der **Abbruch-Taste** (`F3`) kann der Vorgang jederzeit beendet werden.

>Wenn 10 Sekunden lang keine Funktions-Taste (`F1`-`F4`) bestätigt wird, wird der Vorgang beendet und die Hauptebene angezeigt.

_Manuell bewässern:_

1. **Man.-Taste** (`F1`) drücken. Anschließend erscheint `SELECT CHANNEL` für 3 Sekunden auf dem Display.
2. Gewünschten Kanal mit den Tasten **<** **>** (`F1` bzw. `F2`) wählen und mit der **OK-Taste** (`F4`) bestätigen.
3. Manuelle Bewässerungsdauer (`00:30` Minuten sind voreingestellt) mit den Tasten **<** **>** (`F1` bzw. `F2`) wählen (Bsp. `00:15`) und mit der **OK-Taste** (`F4`) bestätigen.

Die manuelle Bewässerung wird gestartet und der aktive Kanal wird angezeigt.

>Wenn die Bewässerungsdauer nicht innerhalb von 10 Sekunden mit der **OK-Taste** bestätigt wird, beginnt die Bewässerung mit der angezeigten Bewässerungsdauer.

_Aktive Bewässerung vorzeitig beenden:_

1. **Man.-Taste** (`F1`) drücken. Anschließend erscheint `SELECT CHANNEL` für 3 Sekunden auf dem Display.
2. Gewünschten Kanal mit den Tasten **<** **>** (`F1` bzw. `F2`) wählen und mit der **OK-Taste** (`F4`) bestätigen.

Die Bewässerung wird beendet und die Hauptebene angezeigt.
