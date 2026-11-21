# PR #130: ci(ci): add npm ecosystem to dependabot for the pnpm workspace

**Gemergt** · gemergt am 2. November 2026 · **+14 / −2** Zeilen in 2 Dateien · Branch `ci/dependabot-npm`

[← Alle Pull Requests](README.md) · [HTML-Fassung](130-add-npm-ecosystem-to-dependabot-for-the-pnpm-wor.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (eine Konfigurationsdatei, ein Doku-Absatz) · Wirkradius: **örtlich** · Nutzen: **mittel** (Sicherheits-Updates für ioredis, zod und die Dev-Abhängigkeiten)
> **Empfohlene Review-Tiefe:** überfliegen

**Ticket:** keins, Folge aus der Security-Pattern-Analyse vom 2026-10-30 (P69) · **Urteile:** entfällt (keine Akzeptanzkriterien)

## Für Marco: Review-Leitfaden

**Was und warum:** Dependabot kennt bisher nur Actions und `container.image`; die pnpm-Abhängigkeiten bekommen keine Versions-PRs, obwohl `pnpm-lock.yaml` seit T1 existiert. Ein neuer Eintrag `npm` öffnet montags einen gruppierten PR für den ganzen Workspace, gleiche Form wie die beiden bestehenden Einträge.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] Ein gruppierter npm-PR pro Woche statt einzelner PRs je Paket (Empfehlung: gruppiert, wie bei Actions).

**Abweichungen vom Ticket:** keine

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
