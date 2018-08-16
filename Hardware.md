# _LOGO!_ Hardware
## Aufbau, Absicherung und Programmierung

Ausgabe Ac

August 2018

## Normen
Es gilt DIN IEC 61131-3 für eine normgerechte SPS.

## Eingangsschutzschaltung 24V

Bauteile
* 4A SMD-Sicherung OMF-125
* Woderstand 0 Ohm
* Kondensator 22nF, 220nF, ...
* Gleichrichter UG18
* Unidirektionale Suppressordiode PJ1409 FMX
* Elektrolytkondensator 220uF 35V

Eingangsschutzschaltung:
```
24V     4A      ___                         
L+ o--|Fuse|---|___|--+--------+----|>|----+--------+--------+--o
      OMF-125    0    |        |    UG18   |        |        |
                      |        |           |        |        |
                     _|_      _|_          Z       ===      _|_ 
                     --- 22n  --- 220n     | FMX   --- 220u ---
                      |        |           |        |        |
                      |        |           |        |        |
 M o------------------+--------+-----------+--------+--------+--o
                      |
                     ===
```
>Abb: Eingangsschutzschaltung 24V

## Eingangsschaltkreise
Allgemeine Beschreibung für Eingangsschaltkreise nach IEC 61131-2 _Input Types 1, 2, 3_ findet sich bei [Beckhoff](http://ftp.beckhoff.com/download/document/Application_Notes/DK9221-0909-0008.pdf). 

Folgend die Beschaltung einer _LOGO!_ __0BA5__

### Eingang 12/24V DC
_LOGO!_ Variante mit __12/24__ bzw. __24__ in der Typenbezeichnung: 

```
      ....
      :
  ----o L+                              o +Ub = 5V
      :                               __|___________     ____
   I1 :    ___                ___    |  1           |   | 
  -->-o---|___|---+------+---|___|--3| 1/6 HEF4050B |2--| MCU
      :    3K6    |      |    270K   |______________|   |____
      :          _|_    .-.                     |8
      :       C1 ---    | | 2K2                ===
  ----o M         |     '-'
      :           |      |
      :...       ===    ===
```
>Abb: Eingangsbeschaltung 12/24V DC

### Eingang 100-240V AC/DC
_LOGO!_ Variante mit __230__ in der Typenbezeichnung: 

```
      ....
  |   :
.-+---o L1                                  
|     :                                       o +Ub = 5V
 /    :                                     __|___________     ____
|  I1 :   ___            ___        ___    |  1           |   | 
'-----o--|___|--|>|--+--|___|--+---|___|--3| 1/6 HEF4050B |2--| MCU
      :  390K        |    R7   |    270K   |______________|   |____
      :             _|_       .-.                     |8
      :        100n ---       | | R8                 ===
  ----o N            |        '-'
      :              |         |
      :...          ===       ===
```
>Abb: Eingangsbeschaltung 100-240V AC/DC


## Ausgangssschaltkreise
Folgend die Beschaltung einer _LOGO!_ __0BA5__

### Relais-Ausgang
An die Ausgänge können verschiedene Lasten angeschlossen werden, z.B. Lampen, Leuchtstoffröhren, Motoren, Schütze usw. Siehe folgend die Eigenschaften der an die _LOGO!_ Variante mit Relaisausgang (Typenbezeichnung mit Buchstabe __R__) angeschlossenen Lasten:

Spannung AC | ohmsche Last | induktive Last \*
------------|--------------|------------------
12/24V AC   | max. 10 A    | max. 2 A
115/120V AC | max. 10 A    | max. 3 A
230/240V AC | max. 10 A    | max. 3 A
>Tab: Schaltvermögen bei Wechselspannung

Spannung DC | ohmsche Last | induktive Last \*
------------|--------------|------------------
12/24V DC   | max. 10 A    | max. 2 A
120V DC     | max. 0,2 A   | max. 0,2 A
240V DC     | max. 0,1 A   | max. 0,1 A
>Tab: Schaltvermögen bei Gleichspannung

\*) stark induktive Last nach IEC 947-5-1 DC13/AC15

Das Relais schaltet ein, wenn der zugehörige Microcontrollerausgang _high_ ist. 
```
                            ...           240V AC
             +Ub = 9V o       :            24V DC o
                      |       :2                  |
                .-----+   .---o--(L1/L+)--|Fuse|--'
                |    _|_  |   :
                |   |___|--/  : Q1 240V/10A
                |     |   |   : 
  ____          '-|<|-+   '---o--.
      |    ___        |       :1 |
  MCU |---|___|--+---|< NPN   :  |
  ____|    47K   |    |E      :  |
                .-.   |         .-.
            27K | |   |         | | RL
                '-'   |         '-'
                 |    |          |
                ===  ===        === (N/M)
```
>Abb: Relais-Ausgang

### Transistor-Ausgang
_LOGO!_ Varianten mit _Transistorausgängen_ (Buchstabe __R__ in der Typenbezeichnung fehlt) sind kurzschluss- und überlastfest. Der Ausgang ist P-schaltend, kann einen maximalen Ausgangsstrom von 0,3 A schalten und besitzt eine Kurzschlussstrombegrenzung von ca. 1 A. Zum Einsatz kommt ein Infineon Leistungs-MOSFET mit Ladungspumpe und stromgesteuertem Eingang vom Typ TS4140. Eine getrennte Einspeisung der Lastspannung ist nicht vorgesehen. 

__Hinweis:__ Beim Einschalten der _LOGO!_ Variante mit _Transistorausgang_ wird ca. 50 Mikrosekunden lang das Signal `1` an die Digitalausgänge gesendet. Eine Parallelschaltung von Ausgängen zur Leistungserhöhung ist nicht zulässig. 

Bauteile
* 4A SMD-Sicherung OMF-125
* SMD PROFET ITS 4140N
* Schottky Diode / Gleichrichter PJ1539 SK34
* Kondensator 10nF, ...

Der PROFET trennt die Verbindung nach Plus und schaltet durch, wenn der zugehörige Microcontrollerausgang _high_ ist. 
```
    ...
24V : L+ 4A       SK34
 ---o--|Fuse|--+--|>|---------------.
    :  OMF125 _|_                   |
    :         --- 220n              |
               |                    |
              ===               2/4 |    :
                                 ||-+    :
                           TS4140||<-    : 
                             +---||-+    : 24V/0.3A
    ____                     |  1   |3   :
        |    ___             |      |  Q :1
    MCU |---|___|--+----+---|< NPN  '----o---.
    ____|    10K   |    |    |E          :   |
                  .-.  _|_   |           :  .-.
              3K3 | |  ---   |           :  | | RL
                  '-'   |    |           :  '-'
                   |    |    |           :   |
                  ===  ===  ===        --o---'
                                       M :2
                                         :
                                       ...
```
>Abb: Transistor-Ausgang

## FAQ

### _LOGO!_ vs. _S7_
Meist werden in der Industrie die "großen" Steuerungen für die Automatisierung von Produktionsstraßen verwendet. Da ist der Kaufpreis nicht so entscheidend. Dafür erhält man aber auch im Produktionsausfall schnell Ersatzteile bzw. die Versorgung ist noch für bis zu 10 Jahre gesichert. Im privaten Bereich ist dies nicht so wichtig. Da zählt der Preis und auch die Anforderung an Funktion und Verfügbarkeit ist geringer. Eine _LOGO!_ Kleinsteuerung ist deutlich günstiger und wenn man ein paar Tage bestimmte Dinge manuell bedienen muss, geht dies meist auch. 

### _LOGO!_ vs. _MCU_
Wenn das Programm auf einen Microcontroller eingebracht ist, dann hat man nur den "nackten" Chip. Eine stabile Spannungsversorgung, die Zuordnung der PINs auf die Ein- und Ausgänge, die Pegelanpasusng für die Eingangssignale, passend geschützte Ausgänge, usw. Das alles muss bedacht dann zusätzlich werden. Bei einer _LOGO!_ musst man sich um diese Dinge wenig Gedanken machen. Technik und Spielerei sind schön, müssen aber auch im Heimumfeld zuverlässig, intuitiv und einfacher als "ohne" funktionieren. Eine _LOGO!_ Lösung kann daher im Zweifel aus Gründen der Wartbarkeit und Nachvollziehbarkeit sinnvoller als eine Controller-Lösung sein. 

### Was macht eine SPS?
Oberflächlich gesehen nur drei Sachen:
* Eingänge lesen
* Logische Verknüpfungen ausführen
* Ausgänge schreiben

Aber eine _LOGO!_ Steuerung macht mehr als das reine Abarbeiten des Schaltprogrammes, z.B. Kommunikation mit der Peripherie, Programmänderungen in RUN-Modus verwalten, Diagnose druchführen usw. Es ist ein eigenes Betriebssystem auf der _LOGO!_ vorhanden, welches diese Aufgaben verwaltet. Näher betrachtet gibt es vielfältige Aufgaben, die die eine Steuerung übernimmt: 
* Kommunikation über PG-Schnittstelle
* Kommunikation mit Erweiterungsmodulen
* Visualisierung
* Datenverwaltung
* Regelung
* Analogwertverarbeitung
* ...

Aber ein Wunderwerk der Technik ist die SPS eher nicht. Genauso wie es unzählige Varianten gibt ein Gerät zu bauen, gibt es unzählige Varianten eine _SPS_ zu bauen.
Eine _SPS_ ist oft nichts anderes als ein _normales Gerät_, dass einige Bits liesst und ausgibt. Daher ist jeder halbwegs geeignete Mikrocontroller schnell genug für den Ablauf einer _SPS_.

Der Hauptaufwand einer _LOGO!_ liegt nicht in der CPU, sondern in der ordentlichen Entkopplung und Schutz der Aus- und Eingänge. Nicht ohne Grund haben sich _SPS_ im Industrieumfeld durchgesetzt. Auch schon vor 15 Jahren waren einige Unternehmer tätig und wollten eigene Kleinsteuerungen mit Standard-Microcontroller verkaufen. Heute will aber Niemend mehr diese Lösungen haben, denn standardisierte und erprobte Industriegeräte sind gefragt. 

### Wieviel Speicher hat die Hardware?
Die größe des Schaltprogramm ist fest vorgegeben und liegt in einem Flash (bzw. EEPROM). Die variablen Teile eines Schaltprogrammes, die Ein- und Ausgaben, Datenbereiche liegen im RAM. Fällt wirklich einmal der Strom aus, so wird die Vorbesetzung von Datenbereichen aus einem Anlaufverfahren durgeführt. Alle Werte haben erst nach einem Zyklus gültige Werte. 

### Wie wird der Remanente Speicher realisiert?
Ich weiß zwar nicht, wie es Siemens macht, könnte mir aber vorstellen, dass die Daten im Betrieb im RAM liegen (somit wäre das Flash vor den vielen Schreibzyklen geschützt). Im falle eines Stromausfalls werden die Daten ins Flasch kopiert (Die Spannungsversorgung der am Kopiervorgang beteiligten Koponenten wird dabei beispielsweise durch ein paar Kondensatoren aufrechterhalten). 

### Wie wird die Ausfallssicherheit bei industrieller Elektronik realisiert?
Wenn es um Fehlererkennung und Behandlung geht, muss man im Betrieb damit rechnen, dass irgend etwas passiert, was nicht zum normalen Ablauf gehört (Kurzschlüsse, Abreißen von Verbrauchern, Verrechnen). Je größer die Gefahr bei Fehlern, desto größer der Schaltungstechnische Aufwand. Für sicherheitsrelevante Funktionen gibt es Normen. Bei [Microchip](http://ww1.microchip.com/downloads/en/AppNotes/01229A.pdf) sind hierzu ein paar der Tests beschrieben. 

### Wie werden die Anforderungen an Temperatur realisiert?
Die Temperaturanforderungen an eine _LOGO!_ sind nicht so hoch wie Vergleichsweise zur Automobiltechnik, die Temperaturbereiche zwischen -40 .. 85 oder 105 oder 125 Grad Celsius kennen. Eigenes hierzu hat aber _Siemens_ die _SIPLUS_ Serie aufgelegt. Bei einem _LOGO! SIPLUS_-Produkt wird eine _LOGO!_ fit gemacht für Temperaturbereiche von -40°C bis +70°C. Hinzu kommt aber auch dass erweiterte Anforderungen an Luftfeuchtigkeit (bis zu 100% RH), mechanische Belastung (wie z.B. Sand und Staub oder Salznebel) oder auch Einsatzorte (Aufstellhöhen bis zu 5000m) dabei umgesetzt werden. 

### Warum keine Programmiersprache wie _C_?
Eine _LOGO!_ Kleinsteuerung programmiert man nicht, sondern es wird ein Schaltprogramm geschrieben für eine Art Interpreter. Der Interpreter übernimmt die Arbeit und als Anwender braucht man sich keinerlei Gedanken darüber machen, das irgendwo ein Speicher überläuft oder ein Pointer falsch gesetzt wurde. Das erstellen eines Schaltprogrammes mit _LOGO!_ SoftComfort ist speziell für die Bedürfnisse einer _LOGO!_ erdacht. Man erhält man ein funktionierendes Programm in kürzerer Zeit. Wenn man z.B. nur zwei Eingänge miteinander verknüpfen will, ist die Wahrscheinlichkeit eine Fehler einzubauen, geringer als bei Assembler oder _C_. 

Auf der anderen Seite kann nichts kompliziertes eingebracht werden, weil es die _Programmierung_ nicht zulässt und ein simples Schaltprogramm ist evtl. für den Anwendungsfall zu langsam, weil es über den internen Interpreter läuft. Die maximale Schaltfrequenz ist nur von der Zykluszeit des Schaltprogramms abhängig. Laut Handbuch liegt die Schaltfrequenz für die Transistor-Ausgänge bei 10Hz (was vergleichsweise langsam ist). Auch eigene Funktionsbausteine können bei einer _LOGO!_ (älterer Bauart) nicht selbst erstellt werden. 

## Quellen
* https://www.mikrocontroller.net/topic/179963
* https://www.mikrocontroller.net/topic/267188
* https://support.industry.siemens.com/tf/ww/de/posts/maximale-schaltfrequenz-der-ausg-nge/51331/?page=0&pageSize=10
* http://www.dse-faq.elektronik-kompendium.de/dse-faq.htm#F.7.10
* https://startingelectronics.org/projects/small-open-source-PLC/PLC-components/
* https://www.circuitsonline.net/forum/view/126854
* https://www.sps-forum.de/simatic/67846-erweiterungsmodul-logo-dm8-12-24r-2.html