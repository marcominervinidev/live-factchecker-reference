# PR #16: chore(process): apply the owner's work-system review of 2026-10-25

**Gemergt** · gemergt am 25. Oktober 2026 · **+531 / −86** Zeilen in 36 Dateien · Branch `process/review-findings-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](016-apply-the-owner-s-work-system-review-of-2026-10.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (nur Steuerdateien, Werkzeuge, Doku; kein Produktcode; ein neuer, nicht verpflichtender CI-Job) · Wirkradius: **System** (Arbeitssystem: Modelle, Review-Kette, CI-Flaky-Regel) · Nutzen: **mittel** (Qualität und Kosten des Prozesses)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** Review des Arbeitssystems durch Marco, 2026-10-25 (R1 bis R10, R9 als Entscheidung Q8) · **Task:** 1 von 1 · **Urteile:** keine (Prozess-PR ohne Abnahmefälle)

## Für Marco: Review-Leitfaden

**Was und warum:** Setzt deine Entscheidungen aus der Durchsicht des Arbeitssystems um: Modelluntergrenzen für alle Review-Rollen mit maschineller Prüfung, Effort des Implementierers nach Ticket-Risiko, Playwright-Belege für den Richter (Vertrag ab Inkrement 2), Testpyramide 80/15/5 mit beratendem Werkzeug, eine Wiederholung statt dreifacher PR-Läufe mit automatischem Flaky-Issue, nur Markdown-Evalberichte im Repo, ein gemeinsames Review-Paket für parallele Reviewer, das Leitfaden-PDF raus. Dokumentiert als Nachtrag 2026-10-25 in ADR 0011.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Schlüssel der Effort-Map auf Englisch (`low`, `medium`, `high`) wie das Risk-Feld der Ticket-Vorlage, nicht `niedrig`/`mittel`/`hoch`; die Rolle `implementer-high-risk` ist entfallen.
- [ ] Testpyramide nicht in CI, sondern nur Review-Paket und Retro.
- [ ] Label `flaky` wird vom Workflow beim ersten Fall angelegt.

**Abweichungen vom Ticket:** `tools/check_eval_report.py` erweitert (nicht ausdrücklich verlangt, aber sonst wäre der Stufe-2-Check nach R8 nie erfüllbar). R9 (PDF entfernen) ist mit Q8 dazugekommen.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
