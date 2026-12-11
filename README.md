# Wagenrennen durch Rom

Römisches Wagenrennen für die Klasse auf drei Strecken:

- **Rom:** Start und Ziel im Circus Maximus, einmal quer durch Rom.
- **Hafen Ostia:** Roms Hafenstadt mit Theater, Thermen, Kornspeichern und dem sechseckigen Hafenbecken des Trajan.
- **Nîmes:** Rundkurs in Südgallien über den Pont du Gard, vorbei an Arena, Maison Carrée und Tour Magne.

- **Alleine üben:** gegen drei Computer-Gespanne.
- **Ewige Bestenliste:** Von jedem Namen die beste Zeit aus allen Klassenrennen, getrennt nach Strecke und nach 1, 2 und 3 Runden (Datenbank: `bestzeiten/r<Runden>/<Name>`, für Ostia mit `o~`, für Nîmes mit `n~` vor dem Namen). Eingetragen wird sie vom Gerät der Rennleitung; löschen kann nur die Lehrperson (Zentrale).
- **Klassenrennen:** Die Lehrperson öffnet «Rennleitung für Lehrpersonen» am Beamer, die Kinder wählen «Klassenrennen» und geben den Code ein.

Die Live-Verbindung läuft über Firebase (Realtime Database, Standort Belgien), siehe `config.js`.
Übertragen werden nur gewählte Römernamen, Teamfarben und Positionen.
