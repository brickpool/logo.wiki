# LOGO! Hardware
## Aufbau, Absicherung und Programmierung

Ausgabe Aa

Juli 2018

## Normen
Es gilt DIN IEC 61131-3 für eine normgerechte SPS.


## Eingangsschaltkreise

### Eingang 12/24V DC

```
    ....
    :
----o L+                              o +Ub = 5V
    :                               __|___________     ____
 I1 :    ___                ___    |  1           |   | 
-->-o---|___|---+------+---|___|--3| 1/6 HEF4050B |2--| MCU
    :    3K6    |      |    270K   |______________|   |____
    :          _|_    .-.                     |8
    :       C1 ---    | | R2                 ===
----o M         |     '-'
    :           |      |
    :...       ===    ===
```
>Abb: Eingangsbeschaltung 12/24V DC

### Eingang 100-240V AC/DC

```
      ....
      :
.-----o L+                                  
|     :                                       o +Ub = 5V
 /    :                                     __|___________     ____
|  I1 :   ___            ___        ___    |  1           |   | 
'-----o--|___|--|>|--+--|___|--+---|___|--3| 1/6 HEF4050B |2--| MCU
      :  390K        |    R7   |    270K   |______________|   |____
      :             _|_       .-.                     |8
      :        100n ---       | | R8                 ===
                     |        '-'
                     |         |
                    ===       ===
```
>Abb: Eingangsbeschaltung 100-240V AC/DC


## Ausgangssschaltkreise

### Relais-Ausgang

```
                            ...       240V AC
            +Ub = 24V o       :        24V DC o
                      |       :2              |
                .-----+   .---o--(L)--|Fuse|--'
                |    _|_  |   :
                |   |___|--/  : Q1 240V/10A
                |     |   |   : 
  ____          '-|<|-+   '---o--(N,M)
      |    ___        |       :1
  MCU |---|___|--+---|< NPN   :
  ____|    47K   |    |E      :
                .-.   |
            27K | |   |
                '-'   |
                 |    |
                ===  ===
```
>Abb: Relais-Ausgang

## FAQ

### LOGO! vs. S7
Meist werden in der Industrie die "großen" Steuerungen für die Automatisierung von Produktionsstraßen verwendet. Da ist der Kaufpreis nicht so entscheidend, aber ob bei Produktionsausfall die Ersatzteile noch in 10 Jahren gibt bzw. schnell verfügbar sind ist nicht gesichert. Hingegen ist im privaten Bereich dies nicht so wichtig, wenn man ein paar Tage bestimmte Dinge manuell bedienen muss. Die LOGO! Kleinsteuerung ist deutlich günstiger

### LOGO! vs. MCU
Bei einer LOGO! musst man sich um bestimmte Dinge wenig Gedanken machen. Wenn das Programm auf einen AVR eingebracht ist, dann hat man nur den "nackten" Chip. eine stabile Spannungsversorgung, die Zuordnung der PINs auf die Ein- und Ausgänge, die Pegelanpasusng für die Eingangssignale, passend geschützte Ausgänge, usw. Das alles muss bedacht werden. Technik und Spielerei sind schön, müssen aber zuverlässig, intuitiv und einfacher als "ohne" funktionieren. Eine LOGO! Lösung würde ich daher im Zweifel aus Gründen der Wartbarkeit und Nachvollziehbarkeit einer Controller-Lösung vorziehen.

### Was macht eine SPS?
Oberflächlich gesehen nur drei Sachen:
* Eingänge lesen
* Logische Verknüpfungen ausführen
* Ausgänge schreiben

Aber eine LOGO! Steuerung macht mehr als das reine Abarbeiten des Schaltprogrammes, z.B. Kommunikation mit der Peripherie, Programmänderungen in RUN-Modus verwalten, Diagnose druchführen usw. Es ist ein eigenes Betriebssystem auf der LOGO! vorhanden, welches diese Aufgaben verwaltet. Näher betrachtet gibt es vielfältige Aufgaben, die die eine Steuerung übernimmt: 
* Kommunikation über PG-Schnittstelle
* Kommunikation mit Erweiterungsmodulen
* Visualisierung
* Datenverwaltung
* Regelung
* Analogwertverarbeitung
* ...

Aber ein Wunderwerk der Technik ist die SPS eher nicht. Genauso wie es unzählige Varianten gibt ein Gerät zu bauen, gibt es unzählige Varianten eine "SPS" zu bauen.
Eine "SPS" ist oft nichts anderes als ein "normales Gerät", dass einige Bits liesst und ausgibt.
Daher ist jeder halbwegs geeignete Mikrocontroller schnell genug für den Ablauf einer SPS.

Der Hauptaufwand einer LOGO! liegt nicht in der CPU, sondern in der ordentlichen Entkopplung und Schutz der Aus- und Eingänge. Nicht ohne Grund haben sich SPS im Industrieumfeld durchgesetzt. Auch schon vor 15 Jahren waren einige Unternehmer tätig und wollten eigene Kleinsteuerungen mit Standard-Microcontroller verkaufen. Heute will aber Niemend mehr diese Lösungen haben, denn standardisierte und erprobte Industriegeräte sind gefragt. 

### Wieviel Speicher hat die Hardware?
Die größe des Schaltprogramm ist fest vorgegeben und liegt in einem Flash (bzw. EEPROM). Die variablen Teile eines Schaltprogrammes, die Ein- und Ausgaben, Datenbereiche liegen im RAM. Fällt wirklich einmal der Strom aus, so wird die Vorbesetzung von Datenbereichen aus einem Anlaufverfahren durgeführt. Alle Werte haben erst nach einem Zyklus gültige Werte. 

### Wie wird der Remanente Speicher realisiert?
Ich weiß zwar nicht, wie es Siemens macht, könnte mir aber vorstellen, dass die Daten im Betrieb im RAM liegen (somit wäre das Flash vor den vielen Schreibzyklen geschützt). Im falle eines Stromausfalls werden die Daten ins Flasch kopiert (Die Spannungsversorgung der am Kopiervorgang beteiligten Koponenten wird dabei beispielsweise durch ein paar Kondensatoren aufrechterhalten). 

### Wie wird die Ausfallssicherheit bei industrieller Elektronik realisiert?
Wenn es um Fehlererkennung und Behandlung geht, muss man im Betrieb damit rechnen, dass irgend etwas passiert, was nicht zum normalen Ablauf gehört (Kurzschlüsse, Abreißen von Verbrauchern, Verrechnen). Je größer die Gefahr bei Fehlern, desto größer der Schaltungstechnische Aufwand. Für sicherheitsrelevante Funktionen gibt es Normen. Bei [Microchip](http://ww1.microchip.com/downloads/en/AppNotes/01229A.pdf) sind hierzu ein paar der Tests beschrieben. 

### Wie werden die Anforderungen an Temperatur realisiert?
Die Temperaturanforderungen an eine LOGO! sind nicht so hoch im Vergleich zur Automobiltechnik -40 .. 85 oder 105 oder 125 Grad. 

### Warum keine Programmiersprache wie C?
Eine LOGO! Kleinsteuerung programmiert man nicht, sondern es wird ein Schaltprogramm geschrieben für eine Art Interpreter. Der Interpreter übernimmt die Arbeit und als Anwender braucht man sich keinerlei Gedanken darüber machen, das irgendwo ein Speicher überläuft oder ein Pointer falsch gesetzt wurde. Das erstellen eines Schaltprogrammes mit LOGO! SoftComfort ist speziell für die Bedürfnisse einer LOGO! erdacht. Man erhält man ein funktionierendes Programm in kürzerer Zeit. Wenn man z.B. nur zwei Eingänge miteinander verknüpfen will, ist die Wahrscheinlichkeit eine Fehler einzubauen, geringer als bei Assembler oder C. 

Auf der anderen Seite kann nichts kompliziertes eingebracht werden, weil es die "Programmierung" nicht zulässt und ein simples Schaltprogramm ist evtl. für den Anwendungsfall zu langsam, weil es über den internen Interpreter läuft. Zum Vergleich, laut Handbuch liegt die max. Schaltfrequenz für die Transistor-Ausgänge bei 10Hz  (was vergleichsweise langsam ist). Auch eigene Funktionsbausteine können bei einer LOGO! (älterer Bauart) nicht selbst erstellt werden. 

## Quellen
https://www.mikrocontroller.net/topic/179963
https://www.mikrocontroller.net/topic/267188
https://support.industry.siemens.com/tf/ww/de/posts/maximale-schaltfrequenz-der-ausg-nge/51331/?page=0&pageSize=10
