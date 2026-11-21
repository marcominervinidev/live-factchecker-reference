# PR #194: feat(detection): Wochen-PR 2026-W45, Turns und Ticks, Claim Extractor Stufe 1, ADR 0013, docker-clean

**Gemergt** · gemergt am 17. November 2026 · **+9916 / −20** Zeilen in 68 Dateien · Branch `week/2026-w45`

[← Alle Pull Requests](README.md) · [HTML-Fassung](194-wochen-pr-2026-w45-turns-und-ticks-claim-extract.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **revertibel** (der Claim-Vertrag ist neu, schemaVersion 1, noch kein Verbraucher außerhalb des Repos) · Wirkradius: **System** (Verträge, `.github/dependabot.yml`, `Makefile`, `.claude/frozen`) · Nutzen: **hoch** (Claim Extractor Stufe 1 ist das Inkrementziel von #29)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Wochen-PR 2026-W45.** Sammelt die Unterbranches, die vom 2026-11-05 bis 2026-11-06 lokal geprüft und per Squash auf `week/2026-w45` gelegt wurden. Owner-Entscheidung vom 2026-11-05, wörtlich: „wir haben jetzt einen Wochenbranch, auf den gehen die einzelnen Unterbranches dann drauf und der geht dann einmal in die Woche, wenn ein Meilenstein geschafft ist, geht denn der nach GitHub.“ Push freigegeben von Marco am 2026-11-16.

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum:** Der Erkennungsdienst bekommt Turns und Ticks in der Session (#28 Task 3) und die erste Stufe des Claim Extractors (#29 Task 1, 1b, 2): Vertrag für das Claim-Event, Modell-Port mit validiertem Aufruf und Mock, Prompt und Claim-Bau. Dazu ADR 0013 (#55), das Owner-Ziel `docker-clean` (#182) und die Dependabot-Pause.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Merge-Art für den Wochen-PR (Empfehlung oben: kein Squash)
- [ ] [Code-Auszug entfernt] wird rot sein (rund 9.900 Zeilen, Sperre 800). Empfehlung: als Ausnahme für den Wochen-PR hinnehmen.

**Abweichungen vom Ticket:** keine über die in den Tickets dokumentierten Owner-Antworten hinaus.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

Ersetzt die Entwürfe #163, #178 und #179 (Owner-Antwort W4 vom 2026-11-06, „w über all ja“: „#163, #178 und #179 werden beim Wochen-Push geschlossen; ihr Inhalt kommt mit dem Wochen-PR“).

Refs #28, #29, #55, #182

🤖 Generated with [Claude Code](https://claude.com/claude-code)
