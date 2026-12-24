---
name: komplett-check
description: Komplett-Check des ESP-Terminals (Logik, Display/Konsole/Weboberflaeche, Anordnung, nichts ausgebaut, Startkombinationen, Befehlsstruktur, Workflows). Ausloeser "mach einen Komplett-Check" / "Komplettcheck" / "komplett Check", optional mit Teil ("... fuer Telnet").
---

# Komplett-Check

Die EINE Beschreibung steht in `doc/komplett-check.md` - zuerst ganz lesen,
dann danach arbeiten. Diese Datei hier ist nur der Einstieg, sie wiederholt
nichts davon (sonst laufen zwei Fassungen auseinander).

Kurz der Rahmen:

1. `git pull --ff-only`; letzter Check = juengste Datei in `doc/komplett-check/`;
   alles seitdem Geaenderte besonders genau ansehen.
2. Den Check als offenen Punkt in die TODO eintragen und den Zwischenstand
   dort nachfuehren.
3. Alle Teile 0-8 aus `doc/komplett-check.md` abarbeiten; nennt der Nutzer einen Teil, nur diesen.
4. Bericht `doc/komplett-check/<JJJJ-MM-TT>.md`, beginnend mit einer
   Zusammenfassung; dieselbe Zusammenfassung in die Antwort.
5. Eindeutige Fehler sofort beheben, Entscheidungen als Frage in die TODO,
   nicht Pruefbares in die PRUEFLISTE der TODO.
