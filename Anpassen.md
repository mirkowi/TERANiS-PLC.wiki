# TERANiS PLC anpassen

## Eingänge und Ausgänge

In der Datei Plc.cpp ist am Anfang der Typ des IO-Systems einzustellen.
Hier wird es in Zukunft mehrere Varianten geben die entsprechend auszukommentieren sind.
Es können auch einfach eigene abgeleitete Klassen erstellt werden.
Hier bitte gern zum Projekt beitragen.

### Revolution-Pi ###
Für den Revolution-Pi muss in der Datei PlcIoRevPi.cpp insbesondere die write-Methode angepasst werden.
Hier müssen die Offsets in das Prozessabbild geschrieben werden, die diese Plc-Instanz schreiben soll.

## Zykluszeit ##
Im Standard ist eine minimale Zykluszeit von 1ms eingestellt.
In der Regel kann das so bleiben.
Wenn eine kleinere CPU-Belastung erwünscht ist, kann diese Zeit in der Datei Plc.h bei '''minCycleSetMs(1)''' vergrößert werden.
Falls diese über 300 gestellt wird, muss auch die maximale Zykluszeit in der Datei PlcTask.h vergrößert werden, da sonst eine Warnung ausgegeben wird.

## Programmcode ##
Der eigentliche Programmcode wird über die Datei teranis_code.h eingebunden.
Diese Datei wird von TERANiS generiert.
Später soll dies unter Linux durch eine dynamische Bibliothek ersetzt werden.
 