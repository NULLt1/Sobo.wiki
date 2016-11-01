## Status Meeting am 25.10.2016

* die andere Projektgruppe aus dem 5.Semester trifft sich immer Donnerstagnachmittag
* Entstehungen, Entscheidungen dokumentieren
* To-Do vor dem Meeting:
    * Themen
    * An welchen Punkten hängt es?
* To-Do nach dem Meeting:
    * aktueller Stand
-> Jeder sollte mit der Entwicklungsumgebung umgehen können
* Tutorials:
    * Video2Brain
    * YouTube
* Ordner oder Dokument in Github anlegen mit Links zu Tutorials
* Fundamentale Sachen ausprobieren:
    * Styling (Mavin)
    * GUI Programmierung (Marvin)
    * String ausgeben
    * Datenbankanbindung (Jan)
    * Ein- und Ausgabe: Push-Nachrichten (Niklas)
    * CMS Anbindung (Christopher)
        * Contenido, Domain Factory, Virtual Machine 
        * Wie viel kostet es bei den verschiedenen Hostern?

### To-Do bis zum nächsten Status Meeting

Für die Testphase tägliche Gewichtserfassung!

1. Gewichtserfassung -> Verlaufskurve
    * konsistenzprüfung (keine Buchstaben)
    * Fehlerkorrektur, wenn man sich beim Gewicht erfassen vertippt
    * Datum, Uhrzeit extra angeben -> nicht nur aktuelle Zeit
    * Tabelle nach editieren
    * Frage nach Wohlbefinden, Größe etc.
        * Option: Frage nicht mehr anzeigen
2. nachträgliches editieren
3. zusätzliche Felder außer Gewicht

### Brainstorming

Ausbaustufe 1
* Textfeld zur Messwerteingabe in kg
* automatische Erfassung des aktuellen Zeitpunkts
* Tabelle mit Paaren aus Messwert + Zeitpunkt
* Speicherung der Daten im Hauptspeicher

Erweiterung "DB-Anbindung"
* Persistente Speicherung der Daten in der internen Datenbank statt im Hauptspeicher

Erweiterung "Grafen"
* Messwerte als Kurven dargestellt

Erweiterung "Konfiguration"
* Alter, Geschlecht, Körpergröße
* Messintervall festlegen

Erweiterung "Push-Nachrichten"
* Aufforderung, das Gewicht einzutragen
* Hinweis darauf, wie lange kein Gewicht mehr erfasst wurde (?)

Erweiterung "Zusätzliche Messwerte"
* aktuelle Körpergröße
* Fragen nach Wohlbefinden
* Fragen nach Essverhalten

Erweiterung "Automatische Übermittlung der Messwerte einer Waage"
* über BLE

Erweiterungen "Push-Nachrichten vom CMS anzeigen"
* Aktuelle Informationen zum Thema Gewicht aus dem CMS einblenden
* Technische Umsetzung? - Artikel im CMS oder Forum? RSS-Feeds?


