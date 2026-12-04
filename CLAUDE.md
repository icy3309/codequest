# Codequest (Mause Quest / Gurt Quest / CapyQuest)

Python-Lern-App im Browser (Level → Aufgabe → automatische Tests) mit Pixel-Maskottchen und drei Modi per Schalter oben: 🐭 **Mause Quest** (hell/rosa, Maus „Mimi“), 🐿️ **Gurt Quest** (Nachthimmel, dickes Erdhörnchen), 🍊 **CapyQuest** (Pixel-Seerosenteich, schwimmendes Capybara mit Orange oder Seerosenblatt). Nur Look, Maskottchen und Titel unterscheiden sich. Für Jasper und seine Freundin; live unter https://icy3309.github.io/codequest/ (GitHub Pages, Repo `icy3309/codequest`, vorher `mausequest`). Das Original im Space-Look liegt unverändert in `../CodingLearning-Backup` – nicht anfassen.

## Kommunikation
- Mit Jasper auf **Deutsch** sprechen. Alle Texte in der App sind Deutsch, per Du, freundlich, mausig.
- Lerninhalte nur ändern, wenn darum gebeten wird – Look & Features ja, Inhalte nein.

## Stack
- Reines HTML/CSS/JS, **kein Build, kein Node**. Globale Funktionen über `<script>`-Tags in fester Reihenfolge in `index.html` (keine ES-Module).
- Python läuft per **Pyodide 0.26.4** in einem Web Worker (`js/runner/`). Test-Logik in `js/runner/harness.py` (läuft auch lokal mit `python3`).
- Online-Teil: **Supabase** (Projekt-Ref `rqvfkpwqozovgqxinfqu`, EU) für Login, Freunde, Ranglisten, Wochenrätsel. Ohne Login läuft alles offline (localStorage, Key `codequest-v1` – nicht umbenennen, sonst ist der Fortschritt weg).

## Wichtige Dateien
- `README.md` – GitHub-Startseite **nur für Spieler** (Beschreibung, Themen, Loslegen). Technisches gehört in `ENTWICKLUNG.md` (Online-Einrichtung, Level-Format, Rätsel-Generator).
- `content/python/t01.js` … `t10.js` – Level als Daten (`addTopic`). Format & Testarten: siehe `ENTWICKLUNG.md` „Ein Level hinzufügen“.
- `js/levels.js` – Level-Ansicht, Terminal (interaktives `input()`), Prüfen, Sterne, „So soll es aussehen“, Fast-Treffer.
- `js/mascot.js` – Maskottchen: Sprite-Sets `MOUSE`, `SQUIRREL`, `CAPY` (Zeichen-Raster 24×14, gleiche Frame-Namen; Capybara: `fix1/2` = abtauchen, `peek` = Kopf raus, Hut `CAPY.hat` orange/leaf), `drawMouse()` wählt nach Modus; `Mascot.react()`, `HeroMouse` (Startseite).
- Modus: `save.theme` (`mouse`/`squirrel`/`capy`) → `data-theme` auf `<html>`; `js/theme-init.js` setzt ihn schon im `<head>` und malt die Teich-Kachel (`--pond`); `setTheme()` in `js/ui.js` wechselt Modus, Logo, Tab-Titel und Favicon (`THEME_INFO`).
- `js/flavor.js` – **alle tierischen Texte je Modus** (Name, Startseiten-Spruch, Sprüche, Ränge, Easter-Egg-Wort/-Texte). Neue tierische Texte immer hier für alle drei Tiere eintragen, nie fest in andere Dateien. Geräusche: `Sound.animal()` (Maus piept, Erdhörnchen tschirpt, Capybara pfeift/schnurrt).
- `js/lexicon.js` + `js/lexicon-data.js` – 📖 Lexikon: Pixel-Buch am rechten Rand öffnet ein Seitenfenster mit allen Befehlen aus gelösten Levels (≥1 ⭐, Feld `from`), nach Thema; Klick klappt Erklärung, Syntax, Beispiel, Ausgabe auf. Neue Befehle in Leveln auch hier eintragen (Beispiel-Ausgabe muss stimmen).
- `js/music.js` (Lofi-Song, WebAudio), `js/easter.js` (Käse-Easter-Egg), `js/feedback.js` (KI-Prompt in die Zwischenablage).
- `js/net.js`, `js/social.js`, `js/ranks.js`, `js/quests.js`, `js/puzzle.js` – Online-Funktionen.
- `supabase/schema.sql` + `supabase/update-*.sql` – Datenbank. `supabase/functions/review` ist **ungenutzt** (altes Claude-Feedback).

## Befehle
- Lokal starten (im Terminal-Tab, nicht per Preview-Tool – das hat keinen Zugriff auf den Desktop-Ordner):
  `cd ~/Desktop/Claude/Code/CodingLearning && python3 -m http.server 8000` → http://localhost:8000
- Inhalte prüfen: http://localhost:8000/verify.html muss **„OK 50“** zeigen (jede Musterlösung besteht, jeder Startcode scheitert).
- Hochladen: `git add -A && git commit -m "…" && git push` → nach ~1 Min live. Danach Live-Seite kurz prüfen.

## Regeln (immer beachten)
- **Cache-Busting:** Nach jeder Änderung an einer JS-/CSS-Datei deren `?v=`-Nummer in `index.html` erhöhen (Worker: `python-worker.js?v=` in `runner.js`, `harness.py?v=` im Worker). Sonst sehen Nutzer die alte Version.
- **Farben nur über CSS-Variablen** (`:root` = Maus, `:root[data-theme="squirrel"]` = Nachthimmel, `:root[data-theme="capy"]` = Teich). Keine festen Farbwerte in Regeln – neue Farbe = neues Token in **allen drei** Blöcken. Jede UI-Änderung in allen drei Modi ansehen (im Capy-Modus braucht Text auf dem Wasser ein helles „Floß“).
- **Editor bleibt „ehrlich“:** kein Auto-Einrücken, keine Auto-Klammern, keine Schrift-Ligaturen. Doppelpunkt & Einrückung sollen gelernt werden. Erlaubt als Hilfe: senkrechte Einrückungslinien je 4 Leerzeichen (`indentGuides()` in `js/editor.js`, Farbe `--guide`).
- **Erwartete Ausgabe muss klar sein:** neue Tests so schreiben, dass „So soll es aussehen“ (aus den sichtbaren Tests generiert) eindeutig ist. Versteckte Tests (`hidden`) gegen Hardcoding.
- Mehr Sterne beim Wiederholen eines gelösten Levels nur nach „🔄 Nochmal von vorn“ (`restartFresh()`, `LV.fresh`) – sonst bleibt es bei den bisherigen Sternen.
- Beim Prüfen ist `random` mit Seed 0 eingefroren (`randint(1, 100)` → 50).
- `prefers-reduced-motion` respektieren; Musik und Soundeffekte müssen getrennt abschaltbar bleiben.
- Mobil (375 px) darf nichts horizontal scrollen.

## Sicherheit (sehr wichtig für Jasper)
- **Niemals committen:** `.puzzle-generator/` (enthält `pepper.txt` und `answers.txt` = Rätsel-Lösungen), Tokens, API-Keys, `sb_secret_…`. Vor jedem Commit `git status` ansehen.
- Der Supabase-Key in `js/config.js` ist der **öffentliche** Publishable Key – das ist okay. Den Secret Key nie verwenden.
- Punkte, Ränge, Rätsel ändern sich **nur über Server-Funktionen** (`record_levels`, `claim_quest`, `submit_puzzle`); Tabellen haben RLS. Keine neuen direkten Schreibrechte für `anon`/`authenticated`.
- Rätsel-Antworten werden **nur auf dem Server** geprüft (Hash mit Pepper aus `app_secrets`). Nie Lösungen oder Hashes ins Frontend.
- Alles, was von anderen Spielern kommt (Namen, Presence), mit `esc()` ausgeben. CSP in `index.html` nur gezielt erweitern.
- Neue Rätsel: `python3 .puzzle-generator/gen_puzzles.py js/puzzles-data.js supabase/puzzles.sql`, dann `puzzles.sql` in Supabase ausführen.

## Datenbank ändern
- Änderungen als neue Datei `supabase/update-N-name.sql` (mehrfach ausführbar: `create or replace`, `if not exists`) **und** in `schema.sql` nachziehen.
- Einspielen über das Supabase-Dashboard (SQL-Editor). Vorher Jasper fragen; danach mit einer Abfrage prüfen. Security Advisor im Dashboard checken.

## Arbeitsweise
- **Diese Datei aktuell halten:** Nach jeder wichtigen Änderung (neue Datei/Funktion, neue Regel, geänderter Befehl, Sicherheits- oder Datenbank-Änderung, erledigter offener Punkt) die CLAUDE.md selbständig im selben Commit anpassen – kurz und knapp, Veraltetes löschen statt nur ergänzen.
- Größere Umbauten erst planen (Plan-Modus), kleine Wünsche direkt umsetzen.
- Nicht zwei Claude-Sessions gleichzeitig in diesem Ordner arbeiten lassen (sonst Git-Worktree nutzen).
- Nach Änderungen im Browser testen (Konsole ohne Fehler), dann committen und pushen, dann Live-Seite prüfen. Nicht am Fortschritt in Jaspers eingeloggtem Konto herumspielen (keine Level für ihn lösen).
- Offen (Stand 22.11.2026): Postanschrift im Impressum (`js/config.js`, `SITE_OWNER`) fehlt; Classic-GitHub-Token nach Ablauf löschen; kostenloses Supabase-Projekt pausiert nach 7 Tagen ohne Nutzung.
