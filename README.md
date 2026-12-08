# USA Sport Radar Bot

Telegram-Bot für US-Sport: NFL, NHL, NBA, MLB und College Football (inkl. CFP).
Live-Scores, Endstände, Tabellen, News, Spielpläne, Favoriten.

Eine Datei (`main.py`), Python, `python-telegram-bot` 21.4, Daten von ESPN (und CFBD für College Football).

## Betrieb

| Teil | Wo |
|---|---|
| Hosting | Render, Web Service, Free-Instance (Oregon) |
| Start | `python main.py` |
| Wachhalten | UptimeRobot pingt die Render-URL (Bot hat einen kleinen Health-Server auf `PORT`, antwortet auf GET und HEAD) |
| Dauerhafte Daten | Upstash Redis (REST) |
| Deploy | Auto-Deploy bei jedem Commit auf `main` |

Die Free-Instance hat **keine Persistent Disk**. Alles, was nach einem Redeploy noch da sein muss, gehört nach Redis.

## Umgebungsvariablen (Render, Environment)

| Name | Zweck |
|---|---|
| `BOT_TOKEN` | Telegram-Bot-Token |
| `OWNER_CHAT_ID` | Telegram-ID des Besitzers (für `/version`, `/fehler`) |
| `UPSTASH_REDIS_REST_URL` | Upstash-Endpoint |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash-Token |
| `CFBD_API_KEY` | College-Football-Data-Key |
| `PORT` | setzt Render selbst |

Keine Tokens in den Code oder ins Repo schreiben.

## Was wo gespeichert ist

| Daten | Ort | Hinweis |
|---|---|---|
| Favoriten, Einstellungen | Redis `favs_all`, `settings_all` | zusätzlich 5 Min. RAM-Cache im Bot |
| Gemeldete Endstände | Redis `live_final_<uid>` | verhindert Endstand-Meldungen nach Redeploy |
| Live-Nachrichten-IDs | Redis `live_msg_ids` | damit alte Live-Meldungen nach Redeploy noch gelöscht werden |
| Stumme Spiele, DND | Redis `muted_games_<uid>`, `dnd_*_<uid>` | |
| CFP-Rangliste | Redis `cfp_cur`, `cfp_prev`, `cfp_last_good` | |
| Live-Zwischenstände | nur RAM | nach Redeploy neu aufgebaut |

## Befehle für den Besitzer

- `/version` zeigt die laufende Version
- `/fehler` zeigt die letzten stillen Fehler

## Änderungsprotokoll

| Version | Änderung |
|---|---|
| V425 | 572 × `except:` → `except Exception:` (Abbruch und Beenden werden nicht mehr verschluckt) |
| V426 | Zwei blockierende `requests` in async-Handlern laufen im Thread |
| V427 | `espn_scoreboard` / `espn_standings` in allen async-Handlern per `asyncio.to_thread` |
| V428 | RAM-Cache für Favoriten und Einstellungen; kein Überschreiben bei Redis-Timeout |
| V429 | Health-Server beantwortet HEAD (UptimeRobot) |
| V430 | News: Headline ist der Link, dahinter das Alter („vor 3 Std.") |
| V431 | 81 weitere blockierende Helfer-Aufrufe per `to_thread` |
| V432 | Bugfix Live-Job: `prev=None` bei fertigem Spiel nach Neustart |
| V433 | Endstände werden pro User in Redis gemerkt, keine Wiederholung nach Redeploy |
| V434–V436 | CFP-Bracket: Texte, Daten (18. und 19.12.), Hinweise nach der Selection Show, Offizielles Feld 2026 |
| V437 | Live-Nachrichten-IDs in Redis |
| V438 | Bugfix „Alte Fenster auto-schließen“ (fehlendes `ctx` in `_cb_edit`), Bowl-Text nach der Selection Show |

## Test-Checkliste nach einem Deploy

1. `/version` zeigt die erwartete Nummer.
2. Render, Logs: keine gelbe `live_score_job`-Warnung nach dem Start.
3. Menüs: Live, Ergebnisse, Tabellen, News, Meine Woche, Favoriten.
4. CFP: Playoffs, Bracket, Top 25.
5. Bei laufendem Spiel: Live-Meldung kommt, die vorherige verschwindet, Endstand genau einmal.
6. Danach einmal redeployen (Manual Deploy → Deploy latest commit): keine alten Endstände, keine liegen gebliebenen Live-Meldungen.
7. Bei Fehlern: `/fehler` und Render-Log.

## Offene Punkte

- Restliche blockierende Aufrufe in f-Strings (14 × `game_line`, 2 × `_team_form`)
- `main.py` in Module aufteilen (erst nach stabilen Tagen)
- Spielplan-Ansicht der CFP, sobald ESPN die Spiele einträgt, wieder prüfen
