# Fahrrinne frei! – Projektanleitung für Claude Code

Browser-Spiel (Deutsch) über das Ausbaggern von Flüssen: Fahrrinne offen halten, Material verwerten, Flotte, Hafen, Handel und Reederei ausbauen. Reines JavaScript (ES-Module), **keine Abhängigkeiten**, kein Build-Zwang. Läuft per `python3 -m http.server` oder als Einzeldatei.

## Befehle
- `npm test` – alle Tests (`node --test`, ca. 35 s, aktuell 176 grün). Vor jedem Commit ausführen.
- `npm start` – lokaler Server auf Port 8000 (`index.html` lädt die Module aus `src/`).
- `npm run build` (`node tools/build-single.mjs`) – erzeugt `dist/fahrrinne-frei.html` (eine Datei, ca. 700 KB, zum Weitergeben). Nach jeder Änderung neu bauen und mit einchecken.
- Screenshots/Browser-Checks: Playwright mit Chromium (`/opt/pw-browsers/chromium`), `globalThis.__dbg()` gibt `{ game, sim, ui }` zurück.

## Sprache und Stil
- Alle Texte im Spiel, Kommentare, Commit-Nachrichten und Antworten an den Nutzer: **Deutsch** (Schweizer Schreibweise: «ss» statt «ß», «CHF»).
- Kommentare erklären das Warum, kurz und auf Deutsch; Code im Stil der Umgebung (kompakt, ein Aussagesatz pro Zeile).
- Zahlenformat `toLocaleString('de-CH')`.

## Architektur
`src/sim/` = Simulation ohne DOM und Canvas (testbar), `src/ui/` = Darstellung, `src/main.js` = Verdrahtung, Eingabe, Panel, Menüs.
- `config.js`: alle Zahlen (CONFIG, UPGRADES, SHIPS, CARGOS, LEVELS, ENDLESS/NIL_WORLD/SEE_WORLD). Neue Werte zuerst hier.
- `sim/game.js`: Klasse `Game` (Geld, Zeit, Karten `maps[]`, Kalender, Wasserstand, Gezeiten, `update(dt)`, `dayEnd()`, `book()` für die Bilanz). Felder von `river`, `traffic`, `fleet`, `port`, `market` gehören zur aktuellen Karte (`mapIdx`); `game.maps[i]` hält sie je Karte.
- `sim/river.js`: Raster 44×36 (`top`, `rock`, `armor`, `keep`, `blobs` ...), Erzeugung, Rutschung, Verlandung, Felsgebiete (`markKeep`, Schwierigkeit über `rockLevel`).
- `sim/fairway.js` (Fahrrinnen-Analyse je Schiffsklasse), `traffic.js` (Schiffe, Spuren, Überholen, Stau-Wächter), `fleet.js` (gemietete Pontons, Automatik, kleine Hafen-Pontons), `dredge.js`/`slice.js` (Baggern im Querschnitt), `port.js`/`harbor.js` (Hafen, Handel, Hafenbecken), `shipping.js` (Reederei, Routen, Erfahrung), `contracts.js`, `market.js`, `plant.js`, `events.js`, `advisor.js` (Tipps), `rank.js` (Level-Stufen und Freischaltungen).
- `sim/calendar.js`: Datum ab 1. März 2010, Jahreszeiten, reale Rhein-Ereignisse, Wasserstand je Schauplatz (`waterSeason`), Gezeiten (`tideAt`, `tideState`).
- `sim/world.js`: Schauplätze (`RHEIN`, `NIL`, `SEE`, `WORLDS`, `sectionOf(k, world)`, `applySection`).
- `sim/achievements.js` (Erfolgs-Serien, Boni, gedeckelt), `sim/missions.js` (wechselnde Ziele, Serie, Beton gewichtet).
- `sim/save.js`: `serializeGame` speichert alle Felder von `Game` ausser `SKIP`; `restoreGame` setzt Standardwerte für neue Felder (`??=`). **Ältere Spielstände müssen weiter laden** (SAVE_VERSION nur erhöhen, wenn es nicht anders geht).
- `ui/render.js` (Karte, HUD, Sprites), `ui/gfx.js` (Gelände mit Hillshade, Jahreszeiten, Themes `rhein`/`nil`/`see`, Felsen, Wasser), `ui/world.js` (Weltkarte), `ui/books.js` (Bilanz), `ui/port.js`, `ui/music.js`/`audio.js`, `ui/touch*.js`, `ui/input.js`.
- Schauplätze (Endlos): `levelById(id)` liefert `ENDLESS` (Rhein), `NIL_WORLD`, `SEE_WORLD`; `level.world`/`level.theme` steuern Abschnitte, Aussehen, Jahreslauf, Gezeiten (`level.tide`), Sandwanderung (`level.sandRate`).

## Wichtige Regeln und Stolpersteine
- **Zufall:** Der Spielzufall `game.rng` ist Teil der Tests und der Spielstände. Neue Zufallsquellen (Ziele, Felsgebiete, Weltkarten) bekommen einen **eigenen** `createRng(...)`, damit bestehende Seeds gleich bleiben.
- **Tests und Prämien:** Erfolge und Ziele zahlen Geld und ändern `_stats`. In Tests, die Geld oder Werte prüfen, `g.achOn = false` setzen (`emptyGame()` macht das schon).
- `SHIPS` hat 6 Klassen (`mega` nur im Seehafen, nicht in `RANK_ORDER`). Änderungen der Katalogs brauchen Anpassungen in Tests (`SHIPS.length`, Pfahlwand-Test).
- Pegel: `game.wl` = Jahreslauf/Ereignis + Gezeiten (`_tide`). Für Vergleiche gegen Normal `wl - _tide` nehmen.
- Terrain wird gecacht (`gfx.js`, Teilaktualisierung). Themes und Jahreszeiten lösen einen vollen Neuaufbau aus (`T.themeId`, `seasonKey`).
- Overlays (`showOverlay`, Menü-Reiter) bauen ihr HTML neu: `<select>` und Eingabefelder mit Fokus nicht neu rendern (`editing()`-Wächter).
- `Bash`-Aufrufe im Cloud-Container liefern manchmal Exit-Code 144 wegen Proxy-Rauschen: nach Ketten (`test && commit && push`) prüfen, ob alles lief.

## Arbeitsweise
- Entwicklungszweig: `claude/epic-pasteur-80qdn6` (zusätzlich auf `main` gepusht, vom Nutzer erlaubt). Kein Pull Request ohne Auftrag.
- Commit-Nachricht auf Deutsch, am Ende die Zeilen `Co-Authored-By: Claude …` und `Claude-Session: …` (siehe Hinweis der Sitzung). Keine Modellkennung in Dateien des Repos.
- Immer: Änderung → `npm test` → `npm run build` → Commit → Push. README (Abschnitte zu Regeln und Konfiguration) mit pflegen.
- Neue Spielelemente brauchen Tests in `tests/sim.test.js` (Simulation) bzw. `tests/ui-logic.test.js` (UI-Logik ohne DOM).

## Aktueller Stand (Funktionen)
Kampagne (Hochrhein, Loreley, Eisernes Tor) und drei Endlos-Spiele (Rhein, Nil, Seehafen mit Gezeiten und Megaschiff), mehrere Karten je Schauplatz mit Weltkarte, Flotte (Pontons verlegbar, kleine Hafen-Pontons), Verkehr mit zweiter Rinne und Überholen, Hafen mit Handel, Reederei mit Routenvorschlägen und Erfahrungsstufen, Bilanz-Dashboard (je Karte), Kalender mit Jahreszeiten und realen Ereignissen, Musik je Jahreszeit, unbaubare Felsgebiete (Inseln bei hoher Schwierigkeit), Erfolge mit dauerhaften Boni, wechselnde Ziele mit Serie, Beton-Ziele und Betonrabatt, Startseite mit Spielauswahl.

## Offene Ideen
- NAS-Hosting mit stündlichem Update und Rangliste (vom Nutzer zurückgestellt).
- Weitere Flüsse (Amazonas, Mississippi, Donau), Ränge mit Titeln und Ponton-Farben, Beton-Lieferaufträge, schärfere Verlandung ohne Beton.
