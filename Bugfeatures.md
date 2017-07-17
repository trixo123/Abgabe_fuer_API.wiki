# Bug-Reports:

## Bug 5:

### Autor des Quellcodes
Lars Müller
### Bug-Report durchgeführt von: 
Lars Müller
### Beschreibung des Fehlers
* **Revision** d0378ab0b33af154faa12a33e21dd249fe8b5b12
* **Ausführung**
Bei dem Ausführen des Haupt-c++-Programms ist bei der Konsoleneingabe der Userspeziefische Pin sichtbar
### wie ist der Fehler zu Reproduzieren
durch ausführen des Programms, nach dem "Einschalten" des Kinos
### Behebung des Fehlers
Quellcode anpassung vornehmen.

### Status
Behoben

___

## Bug 7:

### Autor des Quellcodes
Lars Müller
### Bug-Report durchgeführt von: 
Lars Müller
### Beschreibung des Fehlers
* **Revision** 927365c05359bd30f87186a81311f34962246bfd
* **Ausführung** In der ausführbaren Kino.exe (/c++ projekt/) kann man bei der verdeckten Pinabfrage auch Buchstaben & Zeichen eingeben
### wie ist der Fehler zu Reproduzieren
bei Aufforderung andere Tasten als Zahlen eingeben.
### Behebung des Fehlers
If abfrage, ob Zeichen im Wertebereich liegen
### Status
Behoben
___

## Bug 8:

### Autor des Quellcodes
Lars Müller
### Bug-Report durchgeführt von: 
Lars Müller
### Beschreibung des Fehlers
* **Revision** 24a577740772012b1f6678f4453712ebb5e52819
* **Ausführung** Sobald der Pin eingegeben wurde, wird bei erneutem Durchlauf nicht der Richtige Pin akzeptiert.
### wie ist der Fehler zu Reproduzieren
* 1. Eingeben eines Pins & erneutes aus/einschalten.
oder 
* 2. Bein Aufforderung ein falschen Pin eingeben, danach ist der richtige Pin auch falsch.
### Behebung des Fehlers
Nach Eingabe des Pins ein zurücksetzen der Variable
### Status
Erledigt
___
