# PR #9: docs(process): T1 operations minimum and the release paragraph

**Gemergt** · gemergt am 25. Oktober 2026 · **+31 / −7** Zeilen in 4 Dateien · Branch `process/betriebsminimum`

[← Alle Pull Requests](README.md) · [HTML-Fassung](009-t1-operations-minimum-and-the-release-paragraph.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (Prozess-Doku, Rule, Skill) · Wirkradius: **örtlich** · Nutzen: **hoch** (legt fest, was T1 ohne Hosting-Entscheidung schon tragen muss)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #120 (privates Repo) · **Task:** 1 von 2 (v2-Teil; Plan-Teil im Plan-PR "specs follow the ADR addenda", Commit "T1 carries the operations minimum") · **Urteile:** kein Abnahmelauf

## Für Marco: Review-Leitfaden

**Was und warum:** Die Teile des Betriebs, die sich später nicht nachrüsten lassen, ohne jeden Service anzufassen, stehen jetzt als Pflicht in T1 und in der Service-Vorlage: JSON-Logging mit Feldschema und Verbotsliste (nie Transkripttext, nie private Namen, 30 Tage), `/health` und `/ready`, Token und Kosten je Modellaufruf als Ereignis und Zähler, ein Release-Begriff (Tags `v0.x`, [Code-Auszug entfernt], deploybares Image `:sha`, Rollback = vorheriges `:sha`, git-cliff erst mit dem ersten Tag) und die Pflichtliste der 16 Make-Targets und 5 Skripte, die Hooks und Workflows schon referenzieren. Hosting, Senke und Alarmierung bleiben in #56 (privates Repo) (Research #118 (privates Repo) liegt vor).

```text
.claude/rules/platform.md        Abschnitt "Logging and health" (44/80 Zeilen)
.claude/skills/new-service/SKILL.md  Schritte Entry, Logging, Model calls (27/100 Zeilen)
docs/process/pr-format.md        Absatz "Release" am Dateiende
docs/process/tickets.md          T1-Zeile plus "T1 mandatory list" (gleichlautend zum Plan)
```

*[Abschnitt entfernt: Code-Rundgang]*

**Abweichungen vom Ticket:** keine.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
