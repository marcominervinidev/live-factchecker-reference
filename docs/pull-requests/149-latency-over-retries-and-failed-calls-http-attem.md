# PR #149: fix(evals): latency over retries and failed calls, http_attempts in the run file (#48 task 1)

**Gemergt** · gemergt am 3. November 2026 · **+358 / −24** Zeilen in 8 Dateien · Branch `task/48-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](149-latency-over-retries-and-failed-calls-http-attem.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **Messwerte** (Latenzen bei Retries und Fehlern werden größer, also ehrlicher) · Nutzen: **hoch** (Latenz-Gate misst die Zeit, die der Nutzer wirklich wartet)
> **Empfohlene Review-Tiefe:** mittel

**Ticket:** #48 („Evals-Harness: Latenz bei Retries, Korpus-Hash, Matching und weitere Befunde aus dem Code-Review“), Task 1 „Latenz“

## Für Marco: Review-Leitfaden

**Was und warum:** Befund 1: „Bei einem nicht fatalen Fehler setzt `call_validated()` die Latenz auf 0. `AnthropicAdapter.call()` misst bei einem erfolgreichen Retry nur den letzten Versuch, ohne die vorherigen Versuche und ohne Backoff.“ Jetzt zählt die ganze Zeit ab dem ersten Versuch, Backoff eingeschlossen, auch wenn alles scheitert. Dazu deine Entscheidungen:
- Frage 3 („Sollen `http_attempts` und die Backoff-Summe je Aufruf in der Lauf-Datei stehen?“): ja, jeder Pipeline-Aufruf trägt `http_attempts` und `backoff_seconds`.
- [Sicherheitsdetail entfernt]
- Frage 16 („Ein gescheiterter Aufruf belegt seine volle Dauer auf der simulierten Uhr“): gilt jetzt auch für die Mock-Prüfstufe (Review-Fund).

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine

**Abweichungen vom Ticket:** eine Eingrenzung: AC5 sagt „Jeder Aufruf in der Lauf-Datei trägt `http_attempts` und `backoff_seconds`“. Die Richteraufrufe des Matchings (`matching.py`, gehört Task 3) tragen die Felder noch nicht; sie kommen mit Task 7 dazu.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
