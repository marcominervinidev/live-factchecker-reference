# PR #175: build(deps): align the Stryker version of @lfc/inputs with the workspace (10.1.1)

**Gemergt** · gemergt am 5. November 2026 · **+3 / −3** Zeilen in 2 Dateien · Branch `fix/inputs-stryker-version`

[← Alle Pull Requests](README.md) · [HTML-Fassung](175-align-the-stryker-version-of-lfc-inputs-with-the.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (eine Versionszeile und zwei Zeilen im Lockfile, nur eine Entwicklungsabhängigkeit) · Wirkradius: **örtlich** (`packages/inputs`) · Nutzen: **mittel** (der nächtliche Mutationslauf findet Stryker in `@lfc/inputs` wieder)
> **Empfohlene Review-Tiefe:** überfliegen

**Ticket:** keins · Folge aus #162 (#27 Task 2) und #151 (Dependabot)

## Für Marco: Review-Leitfaden

**Was und warum:** Seit dem Merge von #162 verlangt `packages/inputs` Stryker 10.0.0, während #151 alle anderen Pakete auf 10.1.1 gehoben und die Einträge für 10.0.0 aus `pnpm-lock.yaml` entfernt hat. [Code-Auszug entfernt] läuft trotzdem durch, deshalb blieb die CI grün; der Nachtlauf fände Stryker in `@lfc/inputs` aber nicht. Das zweite Review von #29 Task 1 hat dasselbe Muster dort gefunden (Befund N1: „Ein mit [Code-Auszug entfernt] installierbares, aber kaputt gemergtes Lockfile lässt eine Abhängigkeit still weg“). Der Fehler kam über meinen Merge von `main` in `task/27-2`.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine · **Abweichungen:** keine
