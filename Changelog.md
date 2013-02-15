## Changelog

### Änderungen seit Version 3.12
* Konvertierung auf LS 2013
* Unterstützung mehrerer Abkippseiten beim Hänger
* Automatische Einstellung des seitlichen Abstandes
* Fruchtumfahrung dekativiert (gab zu viele Probleme damit)
* Unterstützung für Rüben/Kartoffelernter
* Optimiertes Wendemanöver beim Dreschen und Häckseln
* Einstellungen im HUD können mit gedrückter STRG-Taste in größeren Schritten verstellt werden.
* Debug-Level in allgemeinen Einstellungen einstellbar
* Abkippen auf der BGA erfolgt während der Fahrt
* Doppelbelegung der EINFG-Taste behoben
* Infomeldung wenn Abfahrer im Verkehr steckt wird wieder angezeigt
* Bedienung von Courseplay mit STRG+7 STRG+8 und STRG+9 statt ohne STRG
* manuelles Rückwärtsfahren: Um einen Kurs rückwärts aufzuzeichnen muss man jetzt die Fahrtrichtung im HUD ändern
* und zig Bugfixes

### Änderungen seit Version 2.2 / 2.4
* **Neuer Modus: Drescher fährt selbst zum abtanken**  
   Mähdrescher können jetzt auch selbstständig zu Hängern am Feldrand fahren. Dazu muss man mit dem Drescher einen Kurs einfahren der einen Wartepunkt enthält. Dieser Wartepunkt ist die Stelle an der auf den Hänger übergeladen wird. Nach dem Überladepunkt muss die Aufzeichnung beendet werden. Dann richtet man den Drescher auf dem Feld aus, schaltet den Helfer ein und ERST DANN stellt man den Abfahrhelfer ein.
   
* **Überladewagen kippen im Überlademodus automatisch ab**  
    Brent Avelanche, Hilken, Agroliner TUW & Co., HAWE SUW 5000, Perard Innerbanne 25,  Kverneland Taarup Shuttle & Co. laden am Überladepunkt automatisch ab. Der Taarup fährt sogar seinen Aufbau hoch und auch wieder runter.
    
* AlternativeTipping von SFM wird voll unterstützt  

* Wendemanöver im Kombimodus wurden überarbeitet

* **A\*Star Pathfinding**  
   Abfahrer versuchen auf dem Feld nicht durch die Frucht zu fahren. Es wird automatisch nach einem Umweg um die Frucht herum gesucht. Wird ein Weg gefunden wird dieser genutzt und der Abfahrer fährt um die Frucht herum. *(Dieses Feature ist noch experimentell)*  
   
* beim speichern von Kursen steigt man nicht mehr aus dem Fahrzeug aus

* Im Feldmodus werden weitere Rundballenpressen unterstützt

* Man kann in den Einstellungen die max. Geschwindigkeit auswählen zwischen *"max Geschwindigkeit"* und *"eingefahrener Geschwindigkeit"*. Das erste ist die alte Einstellung, Courseplay ermittelt die auf der Straße zu fahrende Geschwindigkeit. Bei der zweiten Option wird immer die Geschwindigkeit genutzt die beim Einfahren des Kurses gefahren wurde.

*  man kann auf der letzten Seite der Einstellungen die Haltezeit am Wartepunkt definieren. Ist diese auf *"0"* wartet der Abfahrer am Wartepunkt bis er weitergeschickt wird. Ansonsten wartet er die vorgegebene Zeit am Wartepunkt und fährt dann automatisch weiter (ideal für die *MapWeightStation*).
   
### Änderungen seit Version 2.11
* Neuer Modus: Drescher fährt selbst zum abtanken
* support für das BGA Silo des Giants DLC2
* support für TipAnywhere mod
* support für kommenden Drescher-Autopiloten 3.0.5
* bessere Unterstützung für Ballensammelwagen
* Fehler beim Befüllen von Überladewagen und Abfahrern auf der zweiten Runde gefixt
* selten auftretenden Multiplayer-Callstacks behoben 

### Änderungen seit Version 2.0
* In der Version 2.0 waren leider noch einige Fehler die den Multiplayermodus gestört haben. Diese wurden behoben.
* Neu in dieser Version ist vor allem, dass ihr eure Schlepper nicht mehr mit courseplay nachrüsten müsst. Einfach den Mod ins Modverzeichnis und alle Fahrzeuge sind automatisch damit ausgestattet.
Durch diese Änderung müsst ihr leider in allen bereits umgerüsteten Schleppern den Eintrag `<specialization name="courseplay" />` entfernen.
* Weiterhin wurde in dieser Version das Kombinieren von Kursen verbessert.
* ***Wichtig:*** die Datei aaacourseplay.zip (v2 und kleiner) **muss** aus dem Mod-Verzeichnis gelöscht werden.

### Änderungen seit Version 1.6
Die größte Änderung im courseplay ist natürlich die Multiplayerfähigkeit. Dabei werden beim Spielstart alle Werte und sogar gespeicherte Kurse vom Host an die Clients übertragen. Das kann mitunter ein bisschen dauern ist aber notwendig.  

Neben zahlreichen Bugfixes und Performance-Optimierungen die hier nicht weiter erwähnt werden sollen gibt es im wesentlichen die folgende Neuerungen:  

* Kursverwaltung: Gespeicherte Kurse werden jetzt alphabetisch sortiert und werden immmer global für alle Fahrzeuge gespeichert. Dadurch ist kein Synchronisieren der Kurse zwischen den einzelnen Fahrzeugen mehr nötig und der Speicherverbrauch ist drastisch gesunken.
* Kurse aufnhemen: Das Pausieren der Kursaufnahme wurde überarbeitet. Man kann jetzt die Kursaufzeichnung pausieren und die letzten Wegpunkte löschen. Dabei wird jetzt immer nur der letzte Wegpunkt angezeigt und nicht mehr alle.
* Neu: Kurs Offset
* Dieses Feature ist noch experimentell und soll dafür sorgen, dass der Schlepper den gespeicherten Kurs leicht versetzt abfährt. Gedacht ist dies zum Beispiel für Ballensammelwagen.
* Neue Kurskombination:
* Ihr könnt beim Einfahren eines Kurses jetzt Kreuzungspunkte setzen. Wenn ihr später mehrere Kurse hintereinander ladet werden diese immer am ersten gemeinsamen Kreuzungspunkt (Abstand unter 30 Metern!) zusammengefügt. Damit könnt ihr also auch Teile von Routen wieder verwenden.
* Das Rückwärtsfahren wurden optimiert und sollte jetzt wieder richtig funktionieren.
* Wenn ihr das Spiel speichert werden die Einstellungen eurer Abfahrer mit gespeichert. Nach dem Neuladen müsst ihr also normalerweise nichts mehr einstellen. Die zuvor geladenen Kurse und Einstellungen sollten komplett wieder verfügbar sein.
* Außerdem gibt es neue Symbole für die Wegpunkte und spezielle Wegpunkte wie Kreuzungspunkte und Startpunkte sind auch sichtbar wenn ihr nicht im Fahrzeug seid welches die Route gespeichert hat.

### Änderungen seit Version 1.2
* Neu hinzugekommen sind vor allem der Feldmodus mit dem man Ballen pressen und Heusammeln kann. Der Güllemodus wurde weiter perfektioniert und es ist jetzt auch möglich den Abfahrhelfer in Drescher und Häcksler einzubauen.
   Damit kann man beispielsweise mit Dreschern im Helfermodus Kurse aufzeichnen lassen die man dann später für den Gülle- oder Feldmodus verändern kann.
* Zudem gibt es eine Steuerung des Abfahrhelfers aus dem Drescher heraus. Man kann einen Abfahrhelfer rufen, starten, stoppen und beim Häcksler die Seite des Abfahrers ändern.
* Beim Abfahrhelfer kann man jetzt einstellen bei wieviel Prozenz Füllstand er frühzeitig abfahren soll. Hat ein Abfahrer zum Beispiel einen Füllstand von 90% und der Drescher wendet am Ende des Feldes, fährt der Abfahrer gleich ab und wartet nicht auf das Wendemanöver.
* Zudem fährt der Überladewagen an seinem Überladepunkt wieder zurück aufs Feld wenn er einen gewissen Füllstand unterschritten hat und für etwa 20 Sekunden kein weiterer Abfahrer zum überladen konmmt.
* Außerdem wurde gewünscht, dass der Abfahrhelfer auf der Straße seine Rundumleuchte einschaltet - das tut er jetzt ;)
* Dann gab es natürlich auch noch etwas Feintuning: 
   * Das unsinnige Kreiseln auf dem Feld sollte jetzt vorbei sein
   * HW80 Drehschemel und Agroliner Container werden jetzt auch unterstützt. 


### Änderungen seit Version 1.0
* Als neue Funktionen sind im wesentlichen der Düngemodus und das Rückwärtsfahren hinzugekommen. Außerdem wurde das Fahrverhalten (besonders in Kurven) verbessert und es werden mehr EntladeTrigger (Gras und Silage) erkannt.
* Zudem kann man jetzt gespeicherte Kurse kombinieren indem man mehrere Kurse hintereinander lädt. Wenn man nur einen neuen Kurs laden will muss man allerdings jetzt vorher die Wegpunkte des alten zurücksetzen.
* Außerdem ist der Abfahrhelfer jetzt kein "hireable" mehr, das heißt er verbraucht jetzt Benzin(Dünger..) beim Fahren. Damit der Abfahrer nicht einfach irgendwo stehen bleibt bekommt man eine Warnung sobald der Tank fast leer ist und bei einem minimalen Tankinhalt bleibt der Abfahrhelfer stehen damit man ihn noch bis zur Zapfsäule bekommt.
* Im Menu wurde noch der "BUG" behoben, dass man das Menu mit allen Maustasten steuern konnte.
* Natürlich gab es noch viele weitere kleine Bugfixes.

Dieses Mal geht ein besonders großer Dank an Wolverine, der einen Großteil dieses Updates (Düngemodus und Rückwärtsfahren) implementiert hat.  

Wir haben weiterhin an einer Version 2 die komplett multiplayerfähig ist, die aktuelle Version 1.20 ist aber zumindest im MP vom Host bedienbar.
