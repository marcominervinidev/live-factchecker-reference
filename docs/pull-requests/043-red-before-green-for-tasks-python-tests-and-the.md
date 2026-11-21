# PR #43: fix(process): red before green for tasks, Python tests and the bootstrap base (#42)

**Gemergt** · gemergt am 28. Oktober 2026 · **+1377 / −55** Zeilen in 10 Dateien · Branch `task/42-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](043-red-before-green-for-tasks-python-tests-and-the.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **System** (ein Pflicht-Check in CI) · Nutzen: **mittel**
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #42 · **Task:** 1 von 1 · **Urteile:** kein Abnahmelauf (Werkzeugticket)

## Für Marco: Review-Leitfaden

**Was und warum:** Die Prüfung „red before green“ verlangt, dass eingefrorene Tests auf der Basis rot sind. Bisher scheiterte sie bei Tickets mit mehreren Tasks, weil die Dateien späterer Tasks fehlen. Außerdem übersah sie Python-Tests, und beim allerersten Code-PR konnte sie gar nicht laufen. Jetzt prüft sie genau die Dateien, die dieser PR bringt. Sonar scheitert nicht mehr am Ordner `apps`, den es noch nicht gibt.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] Sonar analysiert auch `scripts/**` (entschieden 2026-10-28).
- [x] Kein Tor 1 für dieses Ticket: Das Ticket repariert das Werkzeug von Tor 1 selbst.

**Abweichungen vom Ticket:** Das Werkzeug ist jetzt in Python geschrieben; `tools/check_red_before_green.sh` ruft es nur noch auf, `ci.yml` bleibt unverändert. `.claude/rules/ci.md` nennt weiter nur das `.sh` (stimmt weiterhin).

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
