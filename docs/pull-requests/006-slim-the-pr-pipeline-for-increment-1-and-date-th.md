# PR #6: ci(ci): slim the pr pipeline for increment 1 and date the advisory gates

**Gemergt** · gemergt am 25. Oktober 2026 · **+30 / −52** Zeilen in 8 Dateien · Branch `process/ci-slim`

[← Alle Pull Requests](README.md) · [HTML-Fassung](006-slim-the-pr-pipeline-for-increment-1-and-date-th.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (CI-Konfiguration und Prozess-Doku) · Wirkradius: **örtlich** (CI) · Nutzen: **mittel** (weniger Minuten und Rauschen in Inkrement 1)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #122 (privates Repo) · **Task:** 1 von 1 · **Urteile:** kein Abnahmelauf (reine CI-Konfiguration ohne Produktcode)

## Für Marco: Review-Leitfaden

**Was und warum:** Inkrement 1 hat keinen Client. Die PR-Pipeline lief trotzdem mit zwei E2E-Shards und einem Stryker-Job, und zwei beratende Fristen hatten kein Datum. Jetzt: ein Shard, Stryker nur nachts bis zum Retro-Beschluss `break`, Sonar beratend bis 2026-11-16 (vier Wochen ab deiner Entscheidung vom 19.10.), Frontend-Stufen in der Teststrategie als "ab Inkrement 2" markiert, nichts gelöscht.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Advisory-Set leer bestätigen.
- [ ] Sonar erst mit dem ersten Service aktivieren statt ab Tag eins?

**Abweichungen vom Ticket:** `pull_request_template.md` Abschnitt "Überlebende Mutanten" und `open-pr` Zeile 25 bleiben stehen, obwohl der Abschnitt bis zur Retro keine Quelle hat ("nichts löschen").

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
