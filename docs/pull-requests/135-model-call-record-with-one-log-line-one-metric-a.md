# PR #135: feat(service-kit): model call record with one log line, one metric and the Session counter

**Gemergt** · gemergt am 3. November 2026 · **+1902 / −26** Zeilen in 13 Dateien · Branch `task/26-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](135-model-call-record-with-one-log-line-one-metric-a.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (Security nach der Herleitung der PR-Vorlage, `.github/pull_request_template.md`: „nicht revertibel = Verträge/Schema, Migration oder Datenverlust, Secrets/Security, CI/Branch-Schutz, nach außen sichtbares Verhalten“ und „hoch = nicht revertibel oder Wirkradius System“: `nosemgrep` in `logger.ts` und der Eintrag für den eingefrorenen `model-call.test.ts` in `.semgrepignore`, Entscheidung 5 unten („Zwei Scanner-Ausnahmen bestätigen?“); Kette: #27 (privates Repo) Task 3 („Session store and Segment routes in the detection service“) und #28 (privates Repo) Task 2 („Tick plan and skip rule“) nutzen die neue Feldart `label` für `segmentId` und `turnId` und `durationMs` als `count`, ein Revert nach deren Merge scheitert am Typecheck. Das Format selbst bleibt internes stdout-Format ohne Vertrag in `packages/contracts`, T7 (#33 (privates Repo), „Model adapter: Anthropic API behind the model port for Claim Extractor, Topic Extractor, Resolver and Verifier“) friert es erst an seinem Tor 1 ein (Ticket #26, „Contracts“: „It is frozen for T7 at T7's gate 1.“). Einstufung am 2026-10-30 vom Gesamtreview angehoben (Reviewer B1: „Merge-Gefahr in drei Entwürfen zu niedrig eingestuft“), vorher mittel/revertibel) · Wirkradius: **dienstübergreifend** (`@lfc/service-kit` startet jeden Dienst; der Logger nimmt `durationMs` jetzt nur noch als ganze Zahl) · Nutzen: **hoch** (Betriebsminimum von Inkrement 1: jeder Modellaufruf mit Tokens und Kosten, Laufsumme je Session vor dem Kontingent)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #26 (privates Repo) („T1b: Operations minimum: model call record with Session counter, retry and flaky list, owner stack targets“) · **Task:** 1 von 2 · **Urteile:** entfällt für Task 1 (AC1 bis AC4 liegen auf Stufe 1, kein Abnahmefall: AC1 „… writes exactly one log line with the event name for a model call … The call also emits exactly one metric with the same tokens and cost“, AC2 „After several model calls for the same Session, the Session counter returns the sum of their tokens and cost.“, AC3 „A record that carries a field outside the fixed list … is refused with an error that names the field.“, AC4 „A record with a missing Session id, a negative or non-integer token count, or a negative or non-finite cost is refused with an error.“; AC11 („`up` starts the owner's stack under the owner's Compose project and returns once every service is healthy.“) und der Kanarienvogel `tests/acceptance/canaries/26.json` gehören zu Task 2)

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum** Jeder Modellaufruf wird jetzt über `createModelCallRecorder` genau einmal als Logzeile `model.called` und einmal als Metrikzeile `model.call` auf stdout geschrieben und zur Laufsumme seiner Session addiert; T7 (#33 (privates Repo), Modelladapter; Ticket #26: „T7 only fills in the real values.“) liefert später nur noch die echten Werte. Der Datensatz hat eine geschlossene Feldliste: ein fremdes Feld (Prompt, Modellantwort, Claim, Name), ein fehlendes Feld oder ein ungültiger Wert wird mit einem Fehler abgewiesen, bevor etwas geschrieben oder gezählt wird. Dafür nimmt die geschlossene Feldliste des Loggers die Felder eines Modellaufrufs auf, und `durationMs` wird eine ganze Zahl.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. Überlebender Mutant M3 akzeptieren?** Empfehlung: akzeptieren, eine exakte Gleichheit auf Gleitkommasummen wäre ein brüchiger Test, und Rundung gehört, wenn überhaupt, zu den Kosten von T7 (#33, Modelladapter).
- [x] **2. Glossar-Eintrag „Model call“ in `CONTEXT.md` bestätigen?** Empfehlung: bestätigen; die Rollen stehen als Beispiele, nicht als geschlossene Liste.
- [x] **3. Erweiterten Feldsatz in `.claude/rules/platform.md` bestätigen?** Empfehlung: bestätigen, sonst widerspricht die Regel dem Code und dem README-Vertrag.
- [x] **4. Zähler im Prozessspeicher, der nie eine Session vergisst, für Inkrement 1 akzeptieren?** Empfehlung: akzeptieren; Folgeticket „Session-Zähler in den Session-Zustand“ (asynchrone `totals`) ist notiert.
- [x] **5. Zwei Scanner-Ausnahmen bestätigen (Rebase-Probe 2026-10-30, `a8be189c`)?** Empfehlung: beide bestätigen.

**Abweichungen vom Ticket:**

- `.claude/rules/platform.md`: Feldsatz additiv erweitert, obwohl das Ticket „stays as it is“ sagt („Log line format: the field set fixed by `.claude/rules/platform.md` stays as it is.“; Entscheidung 3, erweiterter Feldsatz).
- `CONTEXT.md`: Eintrag „Model call“ ergänzt, im Ticket nur unter Annahmen („Glossary: Task 1's PR adds "Model call" … to `CONTEXT.md`“; Entscheidung 2, Glossar-Eintrag).
- Tor-1-Nachtrag vom 2026-10-29 (privates Repo) („Ergänzende eingefrorene Tests `packages/service-kit/src/model-call.metric.test.ts`: Metrik über zwei Aufrufe (Einzelwerte, Summe = `totals`), exakter Schlüsselsatz von Metrik und Labels, fehlende Pflichtfelder …“): neue eingefrorene Datei `model-call.metric.test.ts` (63 Fälle), weil die Tests von Tor 1 die Metrik über mehrere Aufrufe und fehlende Pflichtfelder nicht festhielten.
- [Kontodetail entfernt] Die Commit-Hashes in diesem Text sind die nach dem Rebase auf `main` 22f938f9 am 2026-11-02.

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC1 eine Logzeile, eine Metrik je Aufruf | 1 | `packages/service-kit/src/model-call.test.ts` („record: one log line and one metric per model call (AC1)“, 9 Fälle, davon eine fast-check-Eigenschaft) | ✓ fehlendes Modul `./model-call.ts` |
| AC1 exakte Schlüsselsätze von Logzeile, Metrik, Labels und Werten | 1 | `packages/service-kit/src/model-call.metric.test.ts` („line shape: exact key sets (AC1, README contract)“) | ✓ fehlendes Modul `./model-call.ts` |
| AC1, AC2 Metrik je Aufruf nur mit eigenen Werten, Summe der Metriken = `totals` | 1 | `model-call.metric.test.ts` („metric values: each call on its own, summing to the Session totals“, fast-check) | ✓ fehlendes Modul |
| AC2 Session-Zähler: Summe, zwei Sessions getrennt | 1 | `model-call.test.ts` („totals: the Session counter (AC2)“, fast-check für die Summe) | ✓ fehlendes Modul |
| AC2 Zählen vor dem Schreiben, Option `counter` | 1 | `model-call.metric.test.ts` („record: counted before written, fail-closed“, „counter option: where the totals live“) | ✓ fehlendes Modul |
| AC3 Feld außerhalb der Liste abgewiesen, Wert nie im Fehler | 1 | `model-call.test.ts` („record: a field outside the fixed list is refused (AC3)“, fast-check) | ✓ fehlendes Modul |
| AC3 nur einfache Objekte, einmal gelesen; Nicht-Bezeichner und Symbole nicht wiederholt | 1 | `model-call.metric.test.ts` („record: only a plain object is taken, and it is read once“, „record: a field name that is not an identifier is not echoed“) | ✓ fehlendes Modul |
| AC3, AC4 Labels sind Bezeichner (Tor-1-Nachtrag (privates Repo): „Labels sind Bezeichner, kein Freitext (Security)“) | 1 | `model-call.metric.test.ts` („record: a label is an identifier“, fast-check) | ✓ fehlendes Modul |
| AC4 fehlende Session-Id, ungültige Tokens, ungültige Kosten, fehlendes Tokenfeld (Q5, Tor 1 von #26 (privates Repo): „Fehlt eines der fünf Tokenfelder, wird der Datensatz abgewiesen und das Feld genannt (keine stille 0).“) | 1 | `model-call.test.ts` („record: a missing Session id, a bad token count or a bad cost is refused (AC4)“) | ✓ fehlendes Modul |
| AC4 fehlende Pflichtfelder `costUsd`, `durationMs`, Labels | 1 | `model-call.metric.test.ts` („record: a missing mandatory field is refused (AC4)“) | ✓ fehlendes Modul |
| Logger-Ränder (Tor 1 von #25 (privates Repo), Entscheidung 4: „Logger-Randfälle (… `durationMs` ganzzahlig, `costUsd` ≥ 0) werden in T1b (#26) getestet.“): `durationMs` ganzzahlig | 1 | `packages/service-kit/src/logger.edge.test.ts` („createLogger: amounts > refuses durationMs as a non-integer, names it and writes nothing“) | ✓ 1 rot, 11 grün (die 11 hält der T1-Logger schon) |

124 Fälle auf Stufe 1 (49 + 12 + 63); keine Stufe 2a, 3 oder 4, das Ticket bringt keine Route, keinen Vertrag und kein Dienstverhalten. Rotläufe: `model-call.test.ts` und `logger.edge.test.ts` auf `678a0b8` aufgenommen (sha256 im Manifest), `model-call.metric.test.ts` vom Testdesigner auf task/26-1 (`32866623`, `model-call.ts` beiseitegelegt) geprüft; alle drei werden auf `main` nach #25 (T1, Walking skeleton) neu aufgenommen (Richtlinie F1 Option b, Tor 1 von #25 (privates Repo): „Rot vor Grün (F1, Option b): Für T1 einmalig manuell belegt; der CI-Job wird für den ersten PR von T1 ausgesetzt.“).

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
