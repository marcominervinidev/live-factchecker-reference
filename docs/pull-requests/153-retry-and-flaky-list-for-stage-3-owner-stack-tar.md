# PR #153: feat(platform): retry and flaky list for stage 3, owner stack targets and the dev stage

**Gemergt** · gemergt am 5. November 2026 · **+810 / −20** Zeilen in 22 Dateien · Branch `task/26-2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](153-retry-and-flaky-list-for-stage-3-owner-stack-tar.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** · Wirkradius: **System** (`stack-tests.yml` betrifft jeden PR, main und jede Nacht; das Makefile nutzen CI und du; die Dev-Stufe liegt im Dockerfile des Erkennungsdienstes. Am 2026-10-30 vom Gesamtreview angehoben, Reviewer W12 („Entwürfe passen nicht zum Code“; zu diesem PR: „Wirkradius ‚dienstübergreifend‘, obwohl `stack-tests.yml` jeden PR, main und jede Nacht betrifft. Richtig wäre System; das Risiko bleibt hoch.“)) · Nutzen: **hoch** (Betriebsminimum von Inkrement 1, Tickettitel „Operations minimum: model call record with Session counter, retry and flaky list, owner stack targets“: die Wiederholungsregel R7 aus ADR 0011 (privates Repo) („ein fehlschlagender Test bekommt höchstens eine Wiederholung, besteht er sie, ist er flaky und CI öffnet ein Issue zur Ursachenanalyse“) und dein eigener Aufbau mit je einem Befehl)
> [Sicherheitsdetail entfernt]

[Sicherheitsdetail entfernt]

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum:** Stufe 3 wiederholt ein scheiterndes Szenario auf Wunsch einmal und schreibt jedes Szenario, das erst in der Wiederholung besteht, in eine Liste wackliger Tests. Dazu kommen Make-Ziele, mit denen der Owner seinen eigenen Stack startet und stoppt.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. Owner-Ziele verweigern sich, wenn [Code-Auszug entfernt] gesetzt ist?** Empfehlung: beibehalten.
- [x] **2. AC10-Trockenlauf: [Code-Auszug entfernt] zeigt nur die Befehlszeile mit dem Namen ([Code-Auszug entfernt]; das Verzeichnis kommt exportiert aus [Code-Auszug entfernt] und erscheint nicht), keine Liste je Datei.** Empfehlung: als erfüllt annehmen; eine echte Auflistung bräuchte einen eigenen [Code-Auszug entfernt] im Skript, den du sonst als Folgeauftrag nennst.
- [x] **3. AC14 nur auf Docker Desktop?** Empfehlung: für Inkrement 1 annehmen (dein Aufbau läuft auf dem Mac).
- [x] **4. „[Code-Auszug entfernt] schreibt `flaky.txt` immer“ (Tor-1-Entscheidung Q2: „[Code-Auszug entfernt] schreibt `flaky.txt` immer (leer, wenn nichts wacklig war); `stack-tests.yml` wertet eine fehlende Datei als Fehler.“) heißt: immer, sobald Cucumber lief.** Empfehlung: diese Auslegung annehmen; eine leere Datei in diesem Fall würde „nichts wacklig“ vortäuschen.
- [x] **5. `taskRequirements.2` Punkt 3 im Manifest nur teilweise erfüllt** Empfehlung: annehmen.
- [x] **6. Scanner-Ausnahme bestätigen (Rebase-Probe 2026-10-30, Commit damals `0ba3e066`, heute `5d31e394` „chore(ci): semgrep: ignore the frozen flaky.test.ts of #26 task 2“)?** Empfehlung: bestätigen.
- [x] **7. Gesamtreview Security S1 (medium):** ein Befund zum Umgang mit dem Geheimnis-Verzeichnis; Entscheidung und Behebung stehen im privaten Repo.
- [x] **8. Gesamtreview Security L1 (low):** ein Befund zur Testwiederholung auf Stufe 3; Entscheidung im privaten Repo.

**Abweichungen vom Ticket:**

- AC5 bis AC7 auf Stufe 1 an aufgezeichneten Cucumber-Berichten statt eines Stufe-3-Szenarios, nach Tor-1-Entscheidung Q2 („AC5–AC7 auf Stufe 1 an aufgezeichneten Cucumber-Berichten statt eines Stufe-3-Szenarios, das genau einmal scheitert. Die Verdrahtung RETRIES → Cucumber-Retry → `flaky.txt` belegt Task 2 einmal im PR.“); die Verdrahtung ist einmal mit einem temporären, nicht eingecheckten Szenario belegt (unten, `verify.2`).
- Das Ticket sagt unter „Contracts“: „CI workflows: unchanged. `stack-tests.yml` already sets [Code-Auszug entfernt] and `pr.yml` already reads `flaky.txt`.“; `stack-tests.yml` ändert sich trotzdem (fehlende `flaky.txt` ist ein Fehler, Q2 wie oben). Zusätzliche Pfade nach Q7 („Task 2 bekommt zusätzlich die Pfade `services/detection/Dockerfile` (neue Stufe `dev`: Quell-Mount, kein distroless), `compose.dev.yml`, `.github/workflows/stack-tests.yml` und eine Zeile in `tests/acceptance/README.md`.“).
- [Code-Auszug entfernt] aus dem Ticket heißt im Makefile und Skript [Code-Auszug entfernt], nach Q6. `.gitignore` bleibt unverändert, obwohl das Ticket es unter „Paths“ nennt: `tests/*/reports/` ist schon ignoriert.
- [Sicherheitsdetail entfernt]
- Über das Ticket hinaus nach dem Rebase: `compose.dev.yml` hängt auch `packages/contracts/src` ein (`2900f8e4`, Architektur W12 wie oben), weil der Dienst seit #136 (privates Repo) („segment contract, schemaVersion 1, in Zod with a generated JSON Schema“) und #141 `@lfc/contracts` importiert; das war im Gesamtreview vom 2026-10-30 aufgeschoben, bis #26 Task 2 und #27 Task 3 beide auf `main` sind.
- [Kontodetail entfernt] Die Commit-Hashes in diesem Text sind die des Rebase vom 2026-11-03 (HEAD `2900f8e4` auf `origin/main` `de839423`); alte Hashes stehen nur dort, wo ein Lauf auf einem älteren Stand gemeint ist, und sind dann als „damals“ bezeichnet.
- [Sicherheitsdetail entfernt]

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

Kriterien im Wortlaut des Tickets (#26, „Acceptance criteria“), gekürzt mit „…“.

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC5 („With the retry setting at 1, the stage-3 test target runs a scenario that fails once and passes on its retry. The run is green and the scenario's name appears exactly once in the stage's flaky list.“) | 1 | `scripts/ci/flaky.test.ts` („flakyScenarios (AC5): retry at 1, a scenario fails once and passes on its retry“, 3 Fälle; „flaky.ts CLI: … writes the scenario that failed once and passed on its retry exactly once (AC5)“), Fixture `fails-once-retry-1.ndjson` | ✓ fehlendes Modul `./flaky.ts` |
| AC6 („A scenario that fails on both attempts makes the run red and does not appear in the flaky list.“) | 1 | `scripts/ci/flaky.test.ts` („flakyScenarios (AC6): a scenario fails on both attempts“; CLI-Fall AC6), Fixture `fails-always-retry-1.ndjson` | ✓ fehlendes Modul |
| AC7 („Without the retry setting (the local default), a failing scenario is not retried. The run is red and the flaky list holds no entry.“) | 1 | `scripts/ci/flaky.test.ts` („flakyScenarios (AC7): no retry, a scenario fails“; CLI-Fall AC7), Fixture `fails-once-no-retry.ndjson` | ✓ fehlendes Modul |
| Q2 („[Code-Auszug entfernt] schreibt `flaky.txt` immer (leer, wenn nichts wacklig war)“) | 1 | `scripts/ci/flaky.test.ts` („lists nothing for an empty messages report“, „writes an empty list file for an empty messages report“) | ✓ fehlendes Modul |
| AC8 („A retry setting other than 0 or 1 is refused before any scenario runs, with a message that names the allowed values. No report is written.“): verweigert 2, -1, yes, 0.5; gültig: unset, leer, 0, 1 | 1 | `tools/tests/test_make_targets.py` („test_test_api_refuses_an_invalid_retry_setting_before_any_scenario_runs“, „test_test_api_starts_the_stage_3_run_for_a_valid_retry_setting“) | ✓ 4 Fehlschläge (RETRIES ungültig mit exit 0 angenommen) |
| AC9 („The stage-4 target validates the retry setting in the same way (AC8). While no client exists it stays the no-op from T1 and writes no flaky list.“) | 1 | `tools/tests/test_make_targets.py` („test_test_e2e_refuses_an_invalid_retry_setting_and_writes_no_report“, „test_test_e2e_stays_a_no_op_without_a_flaky_list_for_a_valid_retry_setting“) | ✓ 4 Fehlschläge |
| AC10 | 1 | `tools/tests/test_make_targets.py` („test_make_help_has_exactly_one_line_per_owner_stack_target“, „test_dry_run_of_each_owner_stack_target_exits_0“) | ✓ 11 Fehlschläge (6 fehlende help-Zeilen, 5 × „No rule to make target“) |
| AC10, Trockenlauf `secrets-init` („[Code-Auszug entfernt] zeigt, was angelegt würde, legt nichts an und endet mit 0.“) | Owner | `tests/acceptance/owner/26/owner-stack.feature` (@ac-10) | – (Owner-Fall) |
| AC11 („`up` starts the owner's stack under the owner's Compose project and returns once every service is healthy. The edge then answers the detection service's health route.“), Teil Edge | Abnahme | `tests/acceptance/features/26/owner-stack.feature` (@ac-11, „Once every service is healthy, the edge answers the health route of the detection service“, [Code-Auszug entfernt], Urteil aus `report.json`) | – (Abnahmefall) |
| AC11 bis AC15: `up` (AC11 wie oben), `dev`/`stop`/`restart`/`down` (AC12: „`dev` starts the same stack with the detection service built from the Dockerfile's dev stage. `stop` stops the stack without removing containers or volumes, `restart` brings it back healthy, and `down` removes it.“), fehlendes Geheimnis (AC13: „… `up` and `dev` refuse with a message that names the missing secret by name (never a value) and points to [Code-Auszug entfernt]. No container is started.“), 0700/0600 (AC14: „`secrets-init` creates each missing internal secret as its own file with a random value … (directory 0700, files 0600).“), nie überschreiben (AC15: „`secrets-init` leaves an existing secret file unchanged and says so.“) | Owner | `tests/acceptance/owner/26/owner-stack.feature` (@ac-11 bis @ac-15) | – (Owner-Fälle, deine Ausgabe an Tor 2) |
| Kanarienvogel („The edge serves the token and cost counters of the detection service“) | Abnahme | `tests/acceptance/canaries/26.json` (der Richter muss „passt nicht“ erkennen) | – |
| Verdrahtung RETRIES → Cucumber → `flaky.txt` (`verify.2`, nicht eingefroren) | 3 | temporäres Szenario, Ausgabe unter „So habe ich geprüft“ | – |

Rotläufe beider Dateien auf task/26-1 als Ersatzbasis, Richtlinie F1 Option b (Manifest: „manual red runs, recorded by the main session; the test designer only checked the reasons“; sha256 im Manifest, normalisiert). Die Neuaufnahme auf `main` steht noch aus: Task 1 ist mit #135 gemergt, das Manifest nennt als Basis weiter „task/26-1 (local stand-in for main after #25 and task 1) plus the frozen task-2 files; re-recorded on main after task 1 is merged“. Lücken der eingefrorenen Tests für den Testdesigner (nicht dieser PR), in #44 als N11 („[Code-Auszug entfernt] in `test_make_targets.py` und eine gemischte Fixture für `flaky.test.ts`“): `test_make_targets.py` prüft nicht, dass [Code-Auszug entfernt] bei Cucumber ankommt (das zeigt nur `verify.2`); `flaky.test.ts` hat kein gemischtes Fixture (ein wackliges und ein dauerhaft scheiterndes Szenario im selben Lauf).

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
