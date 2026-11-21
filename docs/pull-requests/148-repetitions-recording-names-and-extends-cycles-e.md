# PR #148: fix(evals): repetitions, recording names and extends cycles end with exit 2 (#48 task 6)

**Gemergt** · gemergt am 3. November 2026 · **+319 / −6** Zeilen in 8 Dateien · Branch `task/48-6`

[← Alle Pull Requests](README.md) · [HTML-Fassung](148-repetitions-recording-names-and-extends-cycles-e.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (Harness-Eingaben: CLI, Config, Mitschnittname) · Nutzen: **mittel** (falsche Eingaben enden sauber mit Exit 2 statt Absturz oder Pfad-Ausbruch)
> **Empfohlene Review-Tiefe:** gründlich bei `mitschnitt.py` und `config.py`, sonst überfliegen

**Ticket:** #48, Task 6 „[Code-Auszug entfernt], Mitschnittname, `extends`-Zyklus“

## Für Marco: Review-Leitfaden

**Was und warum:** Drei Eingabefehler aus dem Code-Review:
- Befund 6: „Mit `-1` endet der Lauf mit einem `IndexError` in `render_md()`. Mit `0` greift still der Wert aus der Config.“ Jetzt: Exit 2 (deine Frage 7: „Exit 2 wie bei allen Eingabefehlern des Harness“), auch für `repetitions` in der Config-Datei (fand das Review zusätzlich: `0` dort ließ eine Restdatei `.checkpoint/…/run.json` zurück).
- Befund 7: „`validate_audio()` und `mitschnitt_path()` lassen `../outside` zu.“ Jetzt: nur Namen nach [Code-Auszug entfernt] ohne `..`, dazu `resolve()` gegen `mitschnitt/` (deine Frage 8).
- Robustheit: „Ein Zyklus in `extends` endet in Endlosrekursion.“ Jetzt: Konfigurationsfehler, Exit 2.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine

**Abweichungen vom Ticket:** eine Ergänzung: `repetitions` in der Config wird jetzt ebenfalls geprüft (Review-Fund, gleiche Regel wie Frage 7).

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
