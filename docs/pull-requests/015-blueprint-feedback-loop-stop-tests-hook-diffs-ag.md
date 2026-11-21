# PR #15: docs(process): blueprint feedback loop; stop-tests hook diffs against origin/main

**Gemergt** · gemergt am 25. Oktober 2026 · **+16 / −6** Zeilen in 7 Dateien · Branch `process/blaupause-rueckfluss`

[← Alle Pull Requests](README.md) · [HTML-Fassung](015-blueprint-feedback-loop-stop-tests-hook-diffs-ag.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

## Was

- `reviewer.md`: neuer Abschnitt **Blueprint feedback** (vierter Ausgabeblock, darf leer sein): projektneutrale Befunde für das private Blaupausen-Repo.
- Skill `retro`: Schritt 9 sammelt Blaupausen-Kandidaten; Skill `lesson`: Ziel `blueprint`; `CLAUDE.md` Learning: eine Zeile zum Rückfluss (Owner entscheidet, Hauptsession öffnet das Issue mit Label `rueckfluss`).
- `stop-tests.sh`: Diff gegen `origin/main` statt lokalem `main` (Regel aus `reviewer.md`); `case`-Zeile in [Code-Auszug entfernt]-Form, weil [Code-Auszug entfernt] auf `main` unter bash 3.2 mit Syntaxfehler abbrach. `test-hooks.sh` grün (55 Fälle), Kontextbudget ok.

## Merge-Gefahr

Risiko niedrig, revertierbar, Wirkradius Prozessdateien. Review-Tiefe: Diff lesen.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
