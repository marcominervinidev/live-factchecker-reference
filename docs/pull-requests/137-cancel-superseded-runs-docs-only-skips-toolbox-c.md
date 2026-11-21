# PR #137: ci(ci): cancel superseded runs, docs-only skips, toolbox cache, quiet nights, make ci-local

**Gemergt** · gemergt am 3. November 2026 · **+1027 / −50** Zeilen in 17 Dateien · Branch `task/68-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](137-cancel-superseded-runs-docs-only-skips-toolbox-c.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (Änderung an CI-Gates; nach der Herleitung der Vorlage zählt CI als nicht revertibel (`.github/pull_request_template.md`: „nicht revertibel = Verträge/Schema, Migration oder Datenverlust, Secrets/Security, CI/Branch-Schutz, nach außen sichtbares Verhalten“). Das Ticket nennt die Änderung revertibel (#68 (privates Repo), Risk: „Revertibility: revertible“), weil ein Revert der Dateien die alten Läufe zurückbringt. [Kontodetail entfernt]
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen (die Pfadregel in `scripts/ci/affected.ts` Zeile für Zeile)

[Kontodetail entfernt]

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

[Kontodetail entfernt] Ein neuer Push bricht den laufenden Lauf seines PR ab. Ein reiner Doku-PR überspringt Image-Build und Stufen 3/4 per Job-Bedingung, sodass [Code-Auszug entfernt] trotzdem grün melden. Die Toolbox kommt aus dem Buildx-Cache, und ein Nachtlauf ohne Änderung an main macht nur den Trivy-Vollscan. Dazu kommt `make ci-local`, das die Pflicht-Checks vor dem Push lokal laufen lässt. Geschätzt, nicht gemessen: ein Code-PR mit überholten Läufen braucht etwa 57 % weniger, ein Doku-PR etwa 35 % weniger je Push, eine ruhige Nacht nur noch wenige Minuten statt etwa 33. Gemessen wird in der ersten Woche nach dem Reset mit [Code-Auszug entfernt].

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] **1. Abweichung von AC4: Der Trivy-Vollscan läuft jede Nacht, auch wenn main unverändert ist.** Empfehlung: **freigeben**.
- [ ] **2. Abweichungen, die strenger sind als AC2.** Empfehlung: **freigeben**.
- [ ] **3. Dependabot bumpt nur `pr.yml` und die anderen Workflows, nicht `scripts/ci/local.sh`.** Empfehlung: **so lassen**.
- [ ] **4. `main.yml` verwirft bei drei schnellen Merges den wartenden Lauf.** Empfehlung: **so lassen**.
- [ ] **5. Der nächtliche `scan` kann private GHCR-Images vermutlich nicht ziehen** Empfehlung: **Folgearbeit in #44** (dort schon als [Nachtrag aus #68](https://github.
- [ ] [Sicherheitsdetail entfernt]

**Abweichungen vom Ticket:**

- AC4 („`nightly.yml` läuft nur, wenn `main` sich seit dem letzten grünen Nachtlauf geändert hat.“): Der Trivy-Vollscan läuft jede Nacht (Entscheidung 1 oben: „Der Trivy-Vollscan läuft jede Nacht, auch wenn main unverändert ist.“).
- AC2 („Ein PR, der nur Doku ändert (`docs/**`, `*.md`, `.claude/**` außer Hooks und Skills mit Code), startet keine Stack-Tests (Stufen 3 und 4) und keinen Image-Build.“): Die Regel ist strenger als der Ticket-Text (Entscheidung 2 oben: „Abweichungen, die strenger sind als AC2“).
- [Kontodetail entfernt] Erst der erste 2a-Lauf auf dem Branch zeigt, ob die apt- und pnpm-Schritte [Code-Auszug entfernt] sind. Den Lauf verlinke ich hier, bevor der PR auf „ready“ geht; bis dahin bleibt er Draft. Der Stack-Cache in `stack-tests.yml` wirkt erst zusammen mit dem `stack-client` aus #25 Task 3 („Edge, image and stage 3; acceptance runner; reference workspace“).
- AC6 („`make ci-local` führt lokal in der Toolbox dieselben Pflicht-Checks aus wie CI“): `ci-local` führt alle im Ticket genannten Checks aus. Zusätzlich nennt es die Checks, die nur in CI laufen (Fallow, Image-Build mit Trivy, PR-Titel, Sonar, Stufe 2b ohne Browser in der Toolbox).
- Zusätzlich, aus der Review: BuildKit per Digest gepinnt, `tools/check_ci_pins.py` als neuer Repository-Check (Entscheidungen 3 und 1 oben: „Dependabot bumpt nur `pr.yml` und die anderen Workflows, nicht `scripts/ci/local.sh`.“ und „Der Trivy-Vollscan läuft jede Nacht, auch wenn main unverändert ist.“). W3 und W4 der Architektur-Review [Quelle nicht gefunden] sind nach #44 („Nacharbeiten aus dem Architektur-Review von T1 Aufgabe 1 (#40)“) verschoben.
- [Sicherheitsdetail entfernt]
- Beim Rebase nach #25 Task 3 („Edge, image and stage 3; acceptance runner; reference workspace“) erledigt (Reviewer W7: „Fremd-Image-Scan nachts nur im Rohlog“; Fix laut Review: „Beim Rebase von task/68-1 dieselbe Tabelle samt Artefakt auch für `scan-third-party`.“): Der Nachtlauf-Job `scan-third-party` aus #25 Task 3 hat keine Zusammenfassung und kein Artefakt wie `scan` (Entscheidung 1 oben: „Der Trivy-Vollscan läuft jede Nacht, auch wenn main unverändert ist.“) und endet immer mit Exit 0, sein Ergebnis steht nur im Rohlog. Er hat seit dem Rebase am 2026-11-02 dieselbe Tabelle in der Job-Zusammenfassung und dasselbe Artefakt. Auf diesem Branch gibt es den Job erst nach dem Rebase; ohne Actions ist die Änderung nur mit actionlint und Prettier prüfbar.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC1 concurrency, main nie abgebrochen | – | keiner; actionlint und Review. Beleg folgt mit dem ersten abgebrochenen PR-Lauf nach dem Push | – |
| AC2 Doku-PR ohne Stack-Tests und Image-Build | 1 | `scripts/ci/affected-docs-only.test.ts` | ✓ (Commit 8a0c2273: `docsOnly` war noch keine Funktion) |
| AC2 Umbenennung Code → `docs/` | 1 | `scripts/ci/affected-changed-since.test.ts` („lists the source and the target of a rename from services/ to docs/“, „keeps the docs-only flag false for code renamed under docs/“, Löschung, äußeres [Code-Auszug entfernt], Ref als Option) | – (mit dem Fix 3c1541fb nachgezogen, nicht eingefroren) |
| AC3 Toolbox-Cache | 2a | erster 2a-Lauf auf GitHub ([Code-Auszug entfernt] bei apt/pnpm); Link folgt vor „ready“ | – |
| AC4 Nachtlauf nur bei Änderung, Sonntag voll | – | keiner; Review. Abweichung: Trivy jede Nacht | – |
| AC5 enge Timeouts | – | actionlint; jeder Job höchstens 15 min, `mutation` 60 min (vorher 120) | – |
| AC6 `make ci-local` | lokal | Lauf an cce93b50: 0 von 25 Checks rot, 128 s; Arbeitsbaum ungleich HEAD → Exit 2; Signalprobe TERM → 143, INT → 130, Stack, Netz, `.secrets/lfc-68-1` und Temp-Ordner weg | – |
| AC6 gleiche Pins in Workflows und ci-local | 1 | `tools/tests/test_check_ci_pins.py` (14 Tests, darunter „this repository agrees“) | – (nicht eingefroren) |

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
