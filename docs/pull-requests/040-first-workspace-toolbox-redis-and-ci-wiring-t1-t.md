# PR #40: build(platform): first workspace, toolbox, Redis and CI wiring (T1 task 1)

**Gemergt** · gemergt am 28. Oktober 2026 · **+4457 / −0** Zeilen in 31 Dateien · Branch `task/25-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](040-first-workspace-toolbox-redis-and-ci-wiring-t1-t.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **nicht revertibel** (das erste Lockfile schaltet alle Code-Jobs in CI ein; die Workflows rufen die Make-Ziele auf) · Wirkradius: **System** · Nutzen: **hoch** (Grundgerüst von Inkrement 1)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #25 · **Task:** 1 von 3 · **Urteile:** kein Abnahmelauf in Task 1 (der Runner kommt mit Task 3)

## Für Marco: Review-Leitfaden

**Was und warum:** Das Repo bekommt seinen ersten pnpm-Workspace mit Lockfile und dazu die Toolbox: einen Container mit Node und pnpm, aufrufbar über [Code-Auszug entfernt]. Außerdem kommen Redis ohne Platte in `compose.yml` und die Make-Ziele, die die CI-Workflows aufrufen. Dazu gehören die drei aus live-factcheck übernommenen Skripte: welche Workspaces betroffen sind, welche Images gebaut werden, und die Vertragsprüfung.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Größe **559 Produktionszeilen** (Ticket: etwa 380, Warnung ab 400, Blockade erst ab 800).

**Abweichungen vom Ticket:**
- `hooks-install` und `toolbox` sind verschoben (siehe oben).
- Zwei Workflow-Schritte `setup-node`: deine Ausnahme D2.
- `nightly.yml` Mutationsjob mit [Code-Auszug entfernt]: deine Ausnahme D4. Ohne das Recht war jeder Nachtlauf mit Code rot.
- `tests/api` hat noch kein `typecheck`, weil `tsc` ohne Eingabedateien abbricht; das kommt mit Task 3.
- gitleaks ist nicht in der Toolbox: Der Pre-Commit-Aufruf in `lefthook.yml` wartet auf den `hooks-install`-PR, bis dahin prüft der gitleaks-Job in CI.

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| @ac-10 | 1 (inkl. fast-check) | `scripts/ci/affected.test.ts` (12 Tests) | ✓ manuell an `8436e14`: „Cannot find module ./affected.ts“ |
| @ac-11 | 1 | `scripts/ci/images.test.ts` (4 Tests) | ✓ manuell an `8436e14`: „Cannot find module ./images.ts“ |
| @ac-12 | 1 (unittest) | `tools/tests/test_check_contract_change.py` (9 Tests) | ✓ 9/9 „scripts/check-contract-change.sh is missing“ |

</details>

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Agent-Bilanz</b></summary>

| Rolle | Modell | Aufrufe | Loops bis grün |
|---|---|---|---|
| implementer | Opus 5.5 (high) | 4 Runden | je 1 |
| reviewer | Opus 5.5 (xhigh) | 2 | – |
| security-reviewer | Opus 5.5 (xhigh) | 2 | – |

</details>

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
