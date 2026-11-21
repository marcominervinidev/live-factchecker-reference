# PR #69: fix(ci): eval report check accepts the measured commit, PR size skips the eval harness

**Gemergt** · gemergt am 1. November 2026 · **+44 / −13** Zeilen in 7 Dateien · Branch `fix/eval-checks`

[← Alle Pull Requests](README.md) · [HTML-Fassung](069-eval-report-check-accepts-the-measured-commit-pr.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (CI-Prüfung, nach Herleitung im Template „CI/Branch-Schutz“; die Änderung lockert zwei Prüfungen gezielt) · Wirkradius: **örtlich** (zwei Skripte unter `tools/`) · Nutzen: **hoch** (ohne den Fix kann kein PR mit Prompt- oder Konfigänderung je grün werden; #126 (privates Repo) hängt daran)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #128 (privates Repo) (Abschluss), entsperrt #126 (privates Repo)

## Für Marco: Review-Leitfaden

**Was und warum:** Die Prüfung „Eval-Bericht“ verlangte einen Bericht, der den Head-Commit des PR nennt. Ein Bericht kann aber nie den Commit nennen, in dem er selbst liegt, und Squash oder Rebase ändern den Commit noch einmal. Jetzt zählt auch ein früherer Commit, an dem die geänderten Prompt- und Konfigdateien schon genau so lauten wie am Head. Die Prüfung der PR-Größe zählt `evals/` nicht mehr als Produktcode.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] `evals/` ganz aus der Größenprüfung nehmen, statt nur Berichte und Mitschnitte auszunehmen (die zählen schon heute nicht).

**Abweichungen vom Ticket:** keine.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
