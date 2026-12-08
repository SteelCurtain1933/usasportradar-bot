# USA Sport Radar 🇺🇸📡

Telegram-Bot für US-Sport: **NFL, NCAAF (College Football inkl. CFP), NBA, NHL, MLB**.

Der Bot bündelt Live-Scores, Tabellen, News, Spielpläne und Favoriten in einer App — statt fünf Liga-Apps und fünf Livetickern.

> Sprache im Bot: Deutsch. Zeitzone im Bot: Europe/Berlin, US-Zeiten werden zusätzlich in ET angezeigt.
> Aktuelle Version: steht im Bot selbst, per `/version` (nur für den Besitzer).

---

## Inhaltsverzeichnis

- [Features](#features)
- [Tech-Stack](#tech-stack)
- [Architektur](#architektur)
- [Datenquellen](#datenquellen)
- [Favoriten, Meine Woche und Event-Countdown](#favoriten-meine-woche-und-event-countdown)
- [Lokal starten](#lokal-starten)
- [Deploy auf Render](#deploy-auf-render)
- [Konfiguration](#konfiguration)
- [Persistenz / Redis-Keys](#persistenz--redis-keys)
- [Tests & Qualität](#tests--qualität)

---

## Features

### Für User

- **Live-Scores und Endstände** für Favoriten-Teams, inkl. Führungwechsel, 2-Minute-Warning (NFL) und Endstand-Meldungen — genau einmal pro Spiel, auch nach einem Redeploy.
- **Meine Woche:** Übersicht über alle Favoriten — Tabellenplatz, Bilanz, CFP-Rang (NCAAF), nächstes Spiel, News-Zähler.
- **Next Games / Heute / Morgen:** Spielpläne, gefiltert nach Liga oder nur eigenen Favoriten.
- **Tabellen:** Liga-Tabellen mit Division, Bilanz, Form und Team-Detail per Zahleneingabe.
- **News:** Schlagzeilen pro Liga / Team, mit Alter der Meldung.
- **Playoffs & CFP:** CFP Top 25, CFP-Bracket, Bowl Games, Playoff-Bilder der Profiligen.
- **Nerd-Modus:** Teams, Regeln und Hall of Famer als Nachschlagewerk.
- **Benachrichtigungen:** Erinnerungen vor Spielbeginn, Live-Scores pro Team einzeln stummschaltbar, Nicht-Stören-Modus mit „Während du weg warst"-Zusammenfassung.
- **Stummschalten:** Einzelne Spiele per Button stumm stellen, ohne die ganze Benachrichtigung abzuschalten.

### Gating statt Spam

Der Bot zeigt Features nur, wenn sie zum User passen:

- **Bowl-Button und Bowl-Countdown** nur für User mit NCAAF-Favorit. Wer nur NHL oder MLB verfolgt, sieht keine Bowls im Hauptmenü oder in Meine Woche. Erreichbar bleiben Bowls trotzdem über `Playoffs → NCAAF → Bowl Games`.
- **Saison-Event-Countdown** nur für favorisierte Ligen: eine Zeile pro Liga, nicht pro Team. Wer vier NFL-Teams favorisiert, sieht die NFL-Zeile trotzdem nur einmal.
- **Meine Woche** wird bei `/start` nur angehängt, wenn Favoriten existieren. Ohne Favoriten bleibt nur das Hauptmenü.

---

## Tech-Stack

| Teil | Entscheidung |
|---|---|
| Sprache | Python 3 |
| Bot-Framework | `python-telegram-bot` |
| HTTP | `requests` (synchrone Calls, in async-Handlern über `asyncio.to_thread`) |
| Hosting | Render, Web Service, Free-Instance (Oregon) |
| Persistenz | Upstash Redis (REST) |
| Wachhalten | UptimeRobot pingt die Render-URL |
| Daten | ESPN APIs, CollegeFootballData (CFBD) für College Football |
| Datei-Layout | aktuell eine Datei: `main.py` |

Die Free-Instance hat **keine Persistent Disk**. Alles, was einen Redeploy überleben muss, gehört nach Redis — nicht in `/tmp`, nicht in lokale JSON-Dateien als einzige Quelle.

---

## Architektur

### Eine Datei — bewusst, nicht aus Faulheit

`main.py` ist aktuell eine einzige, große Datei (15.000+ Zeilen, 200+ Funktionen). Das ist eine bewusste Zwischenentscheidung:

- Ein Deploy = eine Datei ersetzen, kein Import-Graph, der auf Render schiefgehen kann.
- Der Bot ist historisch gewachsen, eine Aufteilung in Module ist geplant — erst nach einer stabilen Phase, nicht mitten in Feature-Arbeit.

### Ablauf im Überblick

```
Telegram-Update
  → CommandHandler (/start, /version, /fehler, ...)
  → CallbackQueryHandler (zentraler Callback-Router)
      → Feature-Handler (Live, Tabellen, News, Meine Woche, Playoffs, ...)
  → Hintergrund-Jobs (Live-Score-Job, Erinnerungen, Aufräumen)
```

Wichtige Muster im Code:

- **Zentraler Callback-Router:** Alle Inline-Buttons laufen über einen Handler. Dort wird auch das Auto-Schließen alter Fenster entschieden — Klick aus dem Hauptmenü schließt vorherige Fenster, Klick aus Meine Woche lässt Meine Woche stehen.
- **Fenster-Modell:** Viele Ansichten sind „Fenster" (eigene Nachrichten). Zurück / Schließen sind explizite Buttons, kein implizites Löschen des Hauptmenüs. Das Hauptmenü bleibt als Anker oben stehen.
- **Kein Raten bei fehlenden Daten:** Wenn ESPN / CFBD keine Daten liefern, steht „keine Daten" da — keine erfundenen Scores, Bilanzen oder Ränge.
- **Still abgefangene Fehler:** Fehler in Handlern werden gesammelt und sind per `/fehler` (nur Owner) einsehbar, statt den User mit Tracebacks zu nerven oder den Bot abstürzen zu lassen.

### Live-System

- Ein Hintergrund-Job pollt regelmäßig die Scoreboards der favorisierten Ligen.
- Pro Spiel wird der letzte bekannte Zustand gehalten. Nur echte Zustandswechsel (Führung, Quarter/Periode, Endstand) erzeugen eine Nachricht.
- **Endstände werden pro User in Redis gemerkt.** Dadurch kommt ein Endstand nach einem Redeploy nicht ein zweites Mal.
- **Live-Nachrichten-IDs liegen in Redis.** Dadurch kann der Bot nach einem Redeploy die alte Live-Meldung eines laufenden Spiels weiterhin ersetzen / löschen, statt eine zweite Kette daneben zu stellen.
- Live-Zwischenstände selbst liegen nur im RAM und werden nach einem Neustart neu aufgebaut.

### Caching

- **Favoriten und Einstellungen:** 5-Minuten-RAM-Cache, Quelle ist Redis. Bei Redis-Timeout wird der Cache nicht mit leerem Inhalt überschrieben.
- **Meine Woche:** 5-Minuten-Cache pro User, inkl. Signatur der Meine-Woche-Einstellungen. Ändert der User die Anzeige-Einstellungen, wird der Cache invalide.
- **CFP-Rangliste:** in Redis, mit letztem gutem Stand als Fallback. Bei ESPN-Ausfall wird der letzte gute Stand genutzt, statt eine leere Liste zu zeigen.
- **CFBD Bowl-Liste:** mehrstündiger Cache, analog zu den CFBD-Records.

### Selbsttest beim Start

Beim Start baut der Bot einmal die wichtigsten Keyboards und reinen Helfer durch (Buttons, Countdown-Logik, Bowl-Filter, Season-Events, Team-Mapping — mit Mock-Daten, ohne Netz).

Schlägt etwas fehl, bekommt nur der Owner eine Start-Nachricht mit `Selbsttest FEHLER`, inkl. betroffener Funktion. Schlägt nichts fehl, steht `Selbsttest OK`.

---

## Datenquellen

### ESPN (Primärquelle)

ESPN liefert Scoreboards, Tabellen, Rankings und Spiel-Details für alle fünf Ligen. Saisonjahre werden nicht hartcodiert, sondern dynamisch aus dem aktuellen Datum berechnet:

- NFL / NCAAF: ab August = aktuelles Jahr, sonst Vorjahr.
- NBA / NHL: ab Oktober = aktuelles Jahr + 1 (ESPN zählt die Saison nach Endjahr, z. B. 2026-27 → `2027`), sonst aktuelles Jahr.
- MLB: aktuelles Jahr.

Champions / historische Titel sind davon ausgenommen — sie sind Geschichte und bleiben mit dem Jahr des Finales.

### CollegeFootballData / CFBD (College-Fallback)

College Football ist der Sonderfall: Nach der Selection Show hat ESPN die Bowl-Spiele oft noch 1–2 Tage nicht im Spielplan, CFBD schon.

Deshalb:

- **Bowl Games** fallen auf CFBD zurück (`/games?seasonType=postseason`, `notes` = Bowl-Name, mehrstündiger Cache).
- CFP-Spiele (Viertelfinale, Halbfinale, Finale, 1. Runde) werden aus der Bowl-Liste herausgefiltert — sie gehören ins CFP-Bracket, nicht in die Bowl-Liste.
- CFBD-Bowls sind klickbar: Jeder Bowl hat eine Detail-Seite (Datum, Countdown, Venue, Status). Live-Score und Reminder für einen Bowl funktionieren erst, sobald ESPN das Spiel führt — dann taucht es auch bei Heute / Live / Next Games auf.

### Weitere Quellen

- Verletzungen: Sleeper (NFL), ESPN (NBA, NHL, MLB). Für NCAAF gibt es keinen offiziellen Injury Report — das steht dann explizit da.
- News: ESPN-Schlagzeilen, Headline ist der Link, dahinter das Alter der Meldung.

---

## Favoriten, Meine Woche und Event-Countdown

### Favoriten

Favoriten sind Teams pro Liga, z. B. `Pittsburgh Steelers (NFL)`, `Georgia Bulldogs (NCAAF)`. Sie steuern:

- welche Live-Scores und Erinnerungen der User bekommt,
- was in Meine Woche steht,
- welche Ligen für Bowl-Button und Event-Countdown relevant sind.

### Legacy-Mapping

Teamnamen ändern sich in der Realität — der Bot mappt alte Favoriten automatisch um, statt sie still sterben zu lassen. Beispiele: Arizona Coyotes → Utah Mammoth, Utah Hockey Club → Utah Mammoth, Oakland Athletics → Athletics.

Suche-Aliase (`oakland`, `coyotes`, `utah hockey club`) lösen ebenfalls auf die neuen Namen auf. In der NHL-Liste stehen dadurch 32 Teams, nicht 34.

### Meine Woche

Meine Woche ist die Übersicht über alle Favoriten. Pro Liga wird gezeigt, was dort zählt:

- NFL / NBA / NHL / MLB: Tabellenplatz, Bilanz, nächstes Spiel.
- NCAAF: Bilanz, CFP-Rang, Status (noch drin / noch im Rennen / raus).

Darunter steht der Saison-Event-Countdown (siehe unten). Die Anzeige ist pro User konfigurierbar (News-Zeile, nächstes Spiel, letztes Ergebnis, CFP-Zeile an/aus).

### Saison-Event-Countdown

In Meine Woche steht pro favorisierter Liga eine Zeile mit dem nächsten Saison-Event:

```
⏳ Countdown - Saison-Events:
🏈 NFL: ⏳ Noch 33 Tage bis NFL Playoffs (10.01.)
🎓 NCAAF: ⏳ Noch 10 Tage bis Bowl Season Start (18.12.)
🏒 NHL: ⏳ Noch 24 Tage bis NHL Winter Classic (01.01.)
```

Pro Liga sind mehrere Events hinterlegt (Beispiele):

- **NFL:** Kickoff, Playoffs, Super Bowl, Draft
- **NCAAF:** Saisonstart, Selection Sunday, Bowl Season Start, CFP Finale
- **NBA:** Saisonstart, Christmas Games, All-Star Game, Playoffs, Finals, Draft
- **NHL:** Saisonstart, Winter Classic, Playoffs, Stanley Cup Finale, Draft
- **MLB:** Opening Day, All-Star Game, Playoffs, World Series

Regeln:

- Es wird immer nur das **nächste** Event pro Liga gezeigt.
- Die Termine sind Kalender-Anker. Fixe Termine (z. B. Super Bowl, Draft) sind exakt, andere (z. B. „Playoffs 10.01.") können um 1–2 Tage vom offiziellen Termin abweichen. Selection Sunday wird dagegen exakt berechnet (Sonntag nach dem ersten Dezember-Samstag).
- Kein Live-Ticker: Der Countdown ist der Stand beim Öffnen von Meine Woche, kein minütlich aktualisierter Timer. Das vermeidet Edit-Spam in Telegram.

---

## Lokal starten

```bash
# 1. Repo klonen
git clone <repo-url>
cd <repo>

# 2. Virtuelle Umgebung (empfohlen)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Abhängigkeiten
pip install -r requirements.txt

# 4. Umgebungsvariablen setzen (siehe unten)
export BOT_TOKEN="..."
export OWNER_CHAT_ID="..."
export UPSTASH_REDIS_REST_URL="..."
export UPSTASH_REDIS_REST_TOKEN="..."
export CFBD_API_KEY="..."

# 5. Starten
python main.py
```

Ohne `BOT_TOKEN` startet der Bot nicht — er gibt dann eine Fehlermeldung aus und beendet sich. Ohne `OWNER_CHAT_ID` startet er normal, schickt aber keine Start-Nachricht und `/version` / `/fehler` sind nicht erreichbar.

---

## Deploy auf Render

- **Service:** Web Service, Free-Instance (Oregon)
- **Start Command:** `python main.py`
- **Auto-Deploy:** bei jedem Commit auf `main`
- **Health-Server:** Der Bot startet einen kleinen HTTP-Server auf `PORT` (setzt Render selbst). Er antwortet auf `GET` und `HEAD` — UptimeRobot pingt die Render-URL, damit die Free-Instance wach bleibt.
- **Wichtig:** Keine Persistent Disk auf der Free-Instance. Persistenz läuft ausschließlich über Upstash Redis.

---

## Konfiguration

| Variable | Zweck | Pflicht |
|---|---:|---|
| `BOT_TOKEN` | Telegram-Bot-Token | ja |
| `OWNER_CHAT_ID` | Telegram-ID des Besitzers, für `/version`, `/fehler`, Start-Nachricht | für Owner-Features ja |
| `UPSTASH_REDIS_REST_URL` | Upstash-Endpoint | ja, für Persistenz |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash-Token | ja, für Persistenz |
| `CFBD_API_KEY` | College-Football-Data-Key, für Bowl-Fallback und CFBD-Records | für College-Features ja |
| `PORT` | setzt Render selbst | nein |

**Keine Tokens in Code oder Repo.** Tokens gehören nur in Render → Environment bzw. lokal in die Shell / `.env` (nicht committen).

### Befehle für den Besitzer

| Befehl | Effekt |
|---|---|
| `/version` | Zeigt die laufende Version + Selbsttest-Status + Anzahl stiller Fehler |
| `/fehler` | Zeigt die letzten stillen Fehler (nur Owner) |

Alle anderen Befehle sind normale User-Befehle und laufen über Buttons — es gibt keine versteckten Admin-Kommandos im Chat.

---

## Persistenz / Redis-Keys

| Daten | Key | Hinweis |
|---|---|---|
| Favoriten | `favs_all` | zusätzlich 5 Min. RAM-Cache |
| Einstellungen | `settings_all` | inkl. Reminder-Zeit, DND, Meine-Woche-Anzeige, zusätzlich 5 Min. RAM-Cache |
| Gemeldete Endstände | `live_final_<uid>` | verhindert Endstand-Dopplung nach Redeploy |
| Live-Nachrichten-IDs | `live_msg_ids` | alte Live-Meldungen nach Redeploy ersetzbar |
| Stumme Spiele, DND | `muted_games_<uid>`, `dnd_*_<uid>` | |
| CFP-Rangliste | `cfp_cur`, `cfp_prev`, `cfp_last_good` | letzter guter Stand als Fallback |
| Live-Zwischenstände | nur RAM | nach Redeploy neu aufgebaut |

---

## Tests & Qualität

### Automatik

- **Syntax:** Jede Version wird vor dem Deploy kompiliert.
- **Selbsttest beim Start:** Keyboards, Countdown-Logik, Bowl-Filter und Season-Events werden mit Mock-Daten geprüft (ohne Netz).
- **Unit-Tests für reine Logik:** Bowl-Filter, Gating (wer sieht Bowls?), Season-Events (Daten + Reihenfolge + Dedup) werden isoliert getestet.

### Manuelle Test-Checkliste nach einem Deploy

1. `/version` zeigt die erwartete Nummer, Start-Nachricht sagt `Selbsttest OK`.
2. Render-Logs: keine gelbe `live_score_job`-Warnung nach dem Start.
3. Menüs: `/start` → Hauptmenü + Meine Woche (nur mit Favoriten), Live, Ergebnisse, Tabellen, News, Favoriten.
4. CFP: Playoffs, Bracket, Top 25.
5. Bowls: `Playoffs → NCAAF → Bowl Games` → Liste, Bowl antippen → Detail-Seite (Datum, Countdown, Venue), Zurück-Button.
6. Gating: Bowl-Button nur mit NCAAF-Favorit. Favorit hinzufügen → Button erscheint, Favorit entfernen → Button verschwindet.
7. Event-Countdown: In Meine Woche steht pro favorisierter Liga genau eine Zeile, keine Liga ohne Favorit.
8. Bei laufendem Spiel: Live-Meldung kommt, vorherige verschwindet, Endstand genau einmal.
9. Danach einmal redeployen (Manual Deploy → Deploy latest commit): keine alten Endstände, keine liegen gebliebenen Live-Meldungen.
10. Bei Fehlern: `/fehler` und Render-Log.
