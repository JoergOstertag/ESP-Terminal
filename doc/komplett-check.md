# Komplett-Check

Ausloeser: "mach einen Komplett-Check" (auch "Komplettcheck", "komplett
Check"). Ohne weitere Angabe das ganze Projekt; nennt der Nutzer einen Teil
("... fuer <Teil>"), nur diesen. Claude startet ihn ueber den Skill
`.claude/skills/komplett-check` (liest diese Datei).

Herkunft: uebernommen aus dem Komplett-Check der Fantasy-Datenbank
(Nutzer 2026-11-07: "Mach eine neue Kategorie komplett Check. ... Merke dir
dafür das in diesem komplett-check gehört: Logikcheck. oberflächen-check.
Check ob alles sinnvoll angeordnet ist. Check das nichts ausgebaut worden ist
was schon mal funktioniert hat. Check das in allen startkombinationen die
Sachen zusammenpassen. Die menüstruktur übersichtlich ist. Der Benutzer in
seinen workflows gut geführt wird."), auf alle eigenen Projekte verteilt am
2026-12-24 ("übernehme die infos zum Komplett check in das Projekt. Mache das
für alle meine eigenen Projekte auf GitHub"). Die allgemeinen Teile 0-7 sind
in allen Projekten gleich; was nur dieses Projekt betrifft, steht in Teil 8.

Diese Datei ist die EINE Beschreibung fuer dieses Projekt. Aendert der
Nutzer, was dazugehoert, hier aendern (und im Changelog vermerken).

Rhythmus: nur auf Ansage (globale Regel "Scans ... weniger haeufig").


## 0. Vorbereitung

- `git pull --ff-only`, Arbeitsbaum ansehen (`git status`).
- Letzter Check = juengste Datei in `doc/komplett-check/` (Name = Datum).
  Alles, was seitdem geaendert wurde (`git log --since=<datum> --stat`,
  Changelog), wird besonders genau angesehen. Gibt es noch keinen: die
  letzten 30 Tage.
- Den Check als offenen Punkt in die TODO eintragen und den Zwischenstand
  dort nachfuehren (er ist lang und kann ueber eine Kontext-Zusammenfassung
  gehen). Arbeiten mehrere Sitzungen am Projekt: als "in Arbeit" markieren,
  TODO committen und pushen.


## 1. Logikcheck

- Werkzeuge zuerst: Build ohne Warnungen, Testsuite gruen, Linter (Python:
  `flake8 --select=F`, dazu `ruff`; Skripte ohne Endung als Dateiliste
  mitgeben), Compiler-Warnungen, `shellcheck` fuer Shell-Skripte.
- Danach gezielt lesen: seit dem letzten Check geaenderte Stellen samt
  Aufrufern und Aufgerufenen; Suchliste der globalen Regel "Logik-Check"
  (verdrehte Bedingungen, Off-by-one, verschluckte Exceptions,
  ungepruefte Rueckgabewerte, nicht geschlossene Ressourcen, Kommentar
  vs. Code ...).
- GLEICHES UEBERALL GLEICH: nicht Datei fuer Datei, sondern QUER pruefen.
  Jede Einstellung/Option, die der Nutzer setzen kann: per grep ALLE
  Stellen suchen, die sie lesen, und pruefen, ob sie dort wirkt. Fuer jede
  zentrale Hilfsfunktion greppen, ob Stellen dasselbe noch selbst machen
  (kopierter Block) - zusammenfassen statt jede Kopie zu flicken, und wo
  es geht als Test festhalten, damit es nicht wiederkommt.
- Rechnet es richtig? Stichproben gegen Datenblatt, Spezifikation oder
  Handrechnung.
- Security-Scan nach der globalen Regel gleich mit (Command Injection,
  Deserialisierung, Credentials, TLS, Temp-Dateien ...); kein Secret und
  keine Interna im Repository (globale Regel "Kein Repository auf GitHub
  enthaelt Secrets oder Interna"), auch nicht in der Historie.
- Der Komplett-Check ersetzt den kompletten Logik-Check und den
  Security-Scan: die Datumszeilen "Letzter Logik-Check", "Letzter
  kompletter Logik-Check" und "Letzter Security-Scan" im TODO-Kopf setzen.


## 2. Oberflaechen-Check

Jede Stelle, an der ein Mensch das Projekt bedient oder abliest:
Weboberflaeche, App, Display, serielle Konsole, Kommandozeile mit `--help`/
`--man`, Ausdrucke, Zeichnungen.
- Webseiten/Apps in Chromium headless als Bild, in den Groessen, in denen
  das Projekt benutzt wird (mindestens PC 1280x720 und Handy 390x844).
  Knoepfe fuer den Finger gross genug (44 px), keine waagerechte
  Rollleiste der ganzen Seite, nichts ueberlappt, Konsole ohne Fehler.
- Meldungen, Hilfetexte und Beschriftungen: verstaendlich, einheitlich,
  in der Sprache des Projekts; Fehler sagen, was zu tun ist.


## 3. Sinnvoll angeordnet?

- Das Haeufigste oben und ohne Suchen erreichbar; Seltenes und
  Gefaehrliches (Loeschen, Zuruecksetzen, Flashen, Formatieren) abgesetzt
  und mit Rueckfrage; Zusammengehoeriges beieinander.
- Gleiches sieht gleich aus und steht an gleicher Stelle.
- Auch im Code und im Repository: liegt jede Datei dort, wo man sie sucht
  (gemeinsame Werkzeuge an einer Stelle, keine Kopien)?


## 4. Nichts ausgebaut, was schon funktioniert hat

- `git log`/`git diff` seit dem letzten Check: entfernte Funktionen,
  Optionen, Befehle, Knoepfe, Menuepunkte, Seiten; geloeschte Tests oder
  Testfaelle.
- Changelog: jede Bitte des Nutzers seit dem letzten Check - ist das
  Ergebnis noch da und tut es noch? Spaetere Aenderungen ueberschreiben
  gern fruehere Wuensche. Widersprechen sich zwei Wuensche: als Frage in
  die TODO.
- README (Ist-Zustand) gegen den Code: steht dort etwas, das es nicht mehr
  gibt, oder fehlt etwas? Dasselbe fuer jede andere Doku-Datei.
- Ausnahme- und Referenzlisten der Tests: sind sie gewachsen? (Nie
  erweitern, um gruen zu werden.)


## 5. Alle Startkombinationen

In jeder sinnvollen Kombination ansehen, ob die Teile zusammenpassen:
- Plattform: Ubuntu, Cygwin, Windows nativ (globale Regel "Alles
  portabel"); was nur nach Aktenlage portabel ist, ehrlich benennen.
- Zustand: erster Start ohne Config/Daten, normaler Betrieb, nach
  Neustart/Stromausfall, nach Update von einer aelteren Version.
- Konfiguration: Vorgaben, alle Schalter, fehlende/fehlerhafte Werte.
- Rolle/Zugang: wer es benutzt (Nutzer, Admin, nicht angemeldet, anderer
  Rechner).
- Daten: leer, viel, Sonderfaelle.
Passt alles zusammen (gleiche Zahlen, Namen, Zustaende an allen Stellen)?


## 6. Menue- und Bedienstruktur

- Menues, Befehlslisten, Optionen, Konsolenbefehle: doppelte Eintraege
  (DOPPELTES IST EIN LOGIKFEHLER - selbst aufloesen, nicht fragen), tote
  Eintraege, Erreichbares ohne Eintrag, Tiefe, Benennung (was der Nutzer
  sagt, nicht interne Namen), Reihenfolge nach Haeufigkeit.


## 7. Workflows

Die Hauptablaeufe Schritt fuer Schritt durchspielen (Liste in Teil 8) und
je Schritt fragen: Weiss der Nutzer, was als Naechstes kommt? Gibt es einen
Rueckweg? Sagt das Programm, wenn etwas fehlt (statt still nichts zu tun)?
Dazu Einrichten auf einem neuen Rechner nach README.


## 8. Projektspezifisch

Board: Guition JC3248W535C (ESP32-S3, 3,5"-Display mit Touch, siehe
README). Fuer Bauen, Flashen, Konsole, WLAN/OTA und Web gelten die
Embedded-Regeln, die `CLAUDE.md` laedt.

Werkzeuge (Teil 1), wie in README "Bauen und flashen":
- `test/host/run.sh` (Host-Tests: Terminal, Emulationen, Tasten, Telnet,
  SVGs) - Pflicht fuer die Arduino-freien Dateien `src/vt100.*`,
  `src/emulationen.cpp`, `src/tasten.*`, `src/telnet.*`.
- `pio.sh run -e jc3248w535c` und `pio.sh run -e jc3248w535c_p3`, beide ohne
  Warnungen (baut nur mit `~/git/esp/global`).
- `test/host/run.sh --svg` und `python3 tools/rs232_zeichnungen.py`, danach
  `git status`: `doc/stecker.svg` und `doc/rs232/*.svg` muessen aktuell sein.

Oberflaechen (Teil 2):
- Display: Terminalseite in allen Zeilenzahlen (10..40) und allen
  Emulationen, Testbild (`test`), Info-, Einstellungs-, WLAN-(QR-) und
  Steckerseite, Wischen und Tippen.
- USB-Konsole (115200 Baud): `help`, jeder Befehl aus der Liste in README
  "Bedienung"; Enter allein zeigt die Hilfe.
- Weboberflaeche `http://esp-terminal.local`: `/`, `/info`, `/bildschirm`,
  `/wifi`, `/update`, `/ringlog`; JSON-API `/api/v1/state`, `/api/v1/do`.
- Zeichnungen `doc/stecker.svg`, `doc/rs232/`.
- Ist das Board nicht da (TODO, PRUEFLISTE Hardware): Host-Tests, Build
  und Quelltext pruefen, alles am Geraet in die PRUEFLISTE.

Quer pruefen (Teil 1, 5, 6):
- Jede Einstellung (Tabelle in README "Bedienung"): Konsole `einst`,
  Display-Einstellungsseite, Weboberflaeche und das Laden aus dem NVS haben
  dieselben Grenzen und Vorgaben (`src/konfig.cpp`,
  `src/einstellungen.cpp`); gesetzt, Neustart, Wert noch da.
- Konsole, Weboberflaeche und JSON-API bieten dieselben Aktionen;
  Konsolenhilfe gleich der README-Liste.
- Quelle UART gegen Telnet: Terminal-Antworten, Echo, BLE-Tastatur,
  `senden`, `tastatur` gehen an die aktive Quelle.
- Emulationen: `vt::Emulation`-Werte nur hinten angefuegt (stehen im
  NVS); Tastenfolgen je Emulation (`src/tasten.cpp`) passen zum Parser.
- Startkombinationen: erster Start ohne WLAN-Daten (Hotspot/Portal), mit
  WLAN, Build ohne Passwoerter (Weg gesperrt), Umgebung
  `jc3248w535c_p3`, `telnet auto` an/aus, ungueltige NVS-Werte.

Hauptablaeufe (Teil 7):
- Erstinbetriebnahme: Flash per USB, WLAN per Konsole/Hotspot/WPS, danach
  OTA.
- Gegenstelle an P1 anschliessen und bedienen (Baud/Format, `tastatur`),
  BLE-Tastatur koppeln, Telnet-Ziel einstellen und verbinden.

Besonderes:
- Oeffentliches Repository: keine Zugangsdaten und keine
  rechnerspezifischen Werte; Passwoerter kommen nur beim Bauen aus der
  Arbeitsumgebung. Push nur auf Ansage (CLAUDE.md).


## Ergebnis

- Bericht `doc/komplett-check/<JJJJ-MM-TT>.md`. Er BEGINNT MIT EINER
  ZUSAMMENFASSUNG (wenige Saetze: wichtigste Funde, was behoben ist, was
  offen ist / zu entscheiden); danach je Teil 1-8, was geprueft wurde (auch
  "nichts gefunden"), Befunde mit Datei:Zeile. Bilder nur als Verweis ins
  Scratchpad, nicht committen.
- Eindeutige Fehler (Absturz, falsche Rechnung, toter Link, verlorene
  Funktion) sofort beheben - nach den ueblichen Regeln (Ursache statt
  Symptom, Tests, Changelog, commit und push).
- Alles, was eine Entscheidung braucht (Anordnung, Menue umbauen, Ablauf
  aendern, widersprechende Wuensche), als Frage in die TODO - nicht
  eigenmaechtig umbauen.
- Was ohne Hardware/Geraet/anderen Rechner nicht pruefbar war: in die
  PRUEFLISTE der TODO (gruppiert nach Ort).
- Am Ende dem Nutzer dieselbe Zusammenfassung wie im Bericht.
