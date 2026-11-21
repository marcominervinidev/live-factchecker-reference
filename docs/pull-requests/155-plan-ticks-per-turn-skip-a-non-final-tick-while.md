# PR #155: feat(detection): plan Ticks per Turn, skip a non-final Tick while its extractor call runs

**Gemergt** · gemergt am 5. November 2026 · **+2046 / −15** Zeilen in 14 Dateien · Branch `task/28-2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](155-plan-ticks-per-turn-skip-a-non-final-tick-while.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Gestapelt:** Dieser PR hat bis zum Merge von #28 Task 1 die Basis `task/28-1`; der Diff zeigt nur Task 2. Nach dem Merge von Task 1 wechselt die Basis auf `main`.

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (zweiseitig, solange #29 nicht gemergt ist: kein Vertrag, kein Schema, keine Daten, kein nach außen sichtbares Verhalten; Tick-Plan und Scheduler sind nirgends verdrahtet) · Wirkradius: **dienstübergreifend** (das Logfeld `turnId` erweitert die geschlossene Feldliste jedes Dienstes in `packages/service-kit/src/logger.ts`, als Art `label`; die Feldliste ist die Schranke aus ADR 0009, Nachtrag 2026-10-27: „schreibt das Log nur Kennungen, die Grundkategorie und den Ausgang, nie Wortlaut, Behauptungssatz oder Namen“; `modelRole` kommt mit #135 („model call record with one log line, one metric and the Session counter“) aus #26 („T1b: Operations minimum“) und wird hier nur benutzt; die Logik liegt in zwei Modulen in `services/detection/src/turns/`. Einstufung am 2026-10-30 vom Gesamtreview angehoben, vorher niedrig/örtlich) · Nutzen: **hoch** (T4 #29 „Claim Extractor stage 1“ und T6 #32 „Topic Extractor: tag list per Session, call per Tick, Topic event“ implementieren den Extractor-Port und bauen auf den Ticks auf; T8 #34 „Measurement path“ liest die Zähler als `skipped_ticks`)
> **Empfohlene Review-Tiefe:** `tick-scheduler.ts` Zeile für Zeile, sonst gezielt die genannten Stellen

**Ticket:** #28 („T3: Turn building and Tick plan“) · **Task:** 2 von 3 · **Urteile:** entfällt. #28 hat auf diesem Branch keinen Abnahmefall: `tests/acceptance/features/` enthält nur `25` und `27`, der Fall `tests/acceptance/features/28/turn-building.feature` kommt mit Task 3; also kein Abnahmelauf und kein Richter. Dein Beleg für T3 ist nach AC18 („The owner's evidence for T3 at gate 2 is the stage-2a run (Turns, Ticks and skip counters on the Golden Set window) quoted in the PR“) der Stufe-2a-Lauf von Task 3.

## Für Marco: Review-Leitfaden

**Was und warum** Aus den Turn-Events von Task 1 macht `createTickPlan` die Ticks: einen, sobald die summierte Sprechzeit eines Turns das nächste Vielfache von 5 s erreicht, nie vor der spätesten Zeit, die die Turn-Events bisher gezeigt haben, und genau eine Abschlussanalyse je Turn zu `endKnownAt` (Port von `tick_plan`, AC8 bis AC10). `createTickScheduler` schickt jeden Tick an Claim Extractor und Topic Extractor, je Extraktor und Turn als eigene Spur mit höchstens einem Aufruf in Flug: Ein nicht-finaler Tick während eines Aufrufs startet nichts, wird gezählt und als `tick.skipped` geloggt, der nächste Aufruf bringt alle noch nicht gesendeten Segmente, und die Abschlussanalyse wird nie übersprungen (Port von `on_tick`, `on_return` und dem `sent`-Cursor, AC11 bis AC15, AC17). Ein fehlgeschlagener Aufruf ist ein verlorener Tick, der die Spur nicht vergiftet; ein Programmierfehler eines Extraktors kommt nach deiner Entscheidung vom 2026-11-03 als Ablehnung von `tick()` zurück, sobald alle Spuren des Ticks fertig sind.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **Art `label` für die Logfelder** Empfehlung: ja.
- [x] **Ein neues Logfeld `turnId`**
- [x] [Sicherheitsdetail entfernt]
- [x] **2. Implementer-Tests neben den eingefrorenen?** Empfehlung: für diesen PR annehmen und die Regel in der Retro klären.

**Abweichungen vom Ticket:**

- Ein neues Logfeld `turnId`, obwohl das Ticket „no new fields“ sagt (Tor 1, 2026-10-29, oben zitiert).
- Ein zweiter neuer Eventname `extractor.failed` neben `tick.skipped`, mit denselben drei Feldern, für den verlorenen Tick aus `erkennung-modellrollen.md` 4.2 (Review-Befund R1 „ein ablehnender Extraktor vergiftete die Spur“, A1, S1 „Spur vergiftet, Fehlertext bis stderr“); das Ticket nennt nur `tick.skipped`.
- `tick()` lehnt bei einem Programmierfehler eines Extraktors ab (Nachtrag-Entscheidung 3); das Ticket kennt keinen Fehlerweg.
- Tick-Zeit: ein nicht-finaler Tick fällt nie vor die späteste bisher gezeigte Zeit (F2); bei einem freigegebenen Lauf ist das die Freigabe (15), AC8 wörtlich und der Harness sagen das `finalizedAt` des Segments (10). Die nicht-finalen Ticks eines Einwurfs fallen mit seiner Abschlussanalyse. Für T8/T9 benannt.
- Reihenfolge: AC14 wird vor „busy“ geprüft, der Harness prüft „busy“ zuerst; mit Ticks aus dem Tick-Plan kein Unterschied (Manifest `taskNotes.2.why`).
- Zeiten: Die Abschlussanalyse eines Einwurfs fällt auf die Rückkehr des ersten Sprechers (Tor 1, 2026-10-29: „15 vs harness audio mode 10: named deviation for T8/T9“), aus Task 1 geerbt.
- 274 Produktionszeilen statt „About 140 production lines“ (`tick-scheduler.ts` 172, `tick-plan.ts` 90, `logger.ts` 12); Rethrow und Freigabezeit brachten 50 dazu.
- Merge-Gefahr höher als im Ticket („Risk: low“, „Blast radius: local“): mittel und dienstübergreifend, weil `turnId` die geschlossene Logfeldliste jedes Dienstes erweitert (Gesamtreview, 2026-10-30).
- Gestapelter PR: `docs/process/pr-format.md` sagt „No stacked PRs: the next task waits for the merge“; dieser PR öffnet mit Basis `task/28-1`, damit beide Tasks in derselben Owner-Stunde lesbar sind. Er wird erst nach Task 1 gemergt.
- Rebase-Konflikte (2026-11-03, [Code-Auszug entfernt] auf `push/28-1` nach dem Rebase auf main mit #135 und #141): `packages/service-kit/src/logger.ts` (`turnId` jetzt Art `label` wie `segmentId`, `modelRole` ist das Feld aus #26 und kommt nicht mehr von #28, `durationMs` bleibt `count`) und `.claude/rules/platform.md` (die Feldliste aus #26 bekommt `turnId`). Der Text von `c95c1faa` nennt noch `modelRole` („logger.ts head comment names the owner decision of 2026-10-29 for `turnId` and `modelRole`“); sein Diff bringt nur `turnId`.
- Nachgezogen am 2026-11-03: `74e1eff9` heißt jetzt „feat(service-kit): log field turnId for tick.skipped (#28 task 2)“; `3d864eb4` sagt „Owner decisions 3 and F6 of 2026-10-30, approved on 2026-11-03“ und `47326220` „Owner decision F2 of 2026-10-30, approved on 2026-11-03“ (statt „Pending owner decision … Drop this commit on a ‚no'“); `5637b6f8` „docs(service-kit): readme names turnId in the closed field set and the labels (#28 task 2)“ wendet den Patch zu Gesamtreview W4/W6 an.
- Pfade über die Liste von Task 2 hinaus: `packages/service-kit/src/logger.ts`, `.claude/rules/platform.md` (beide in `taskNotes.2` vorgesehen), `.claude/rules/pipeline.md`, `services/detection/README.md`, `packages/service-kit/README.md` (`5637b6f8`).
- Rotläufe: Das Manifest führt die drei ursprünglichen Task-2-Dateien weiter auf der Ersatzbasis `48701d40`, die drei Nachtragsdateien mit „pending: main session“. Den Beleg im PR liefert der CI-Job „red before green“: er läuft die eingefrorenen Dateien auf main selbst; der Manifest-Eintrag zählt nur für eine Basis ohne `pnpm-lock`.

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC8 („a Tick falls due at the `finalizedAt` of the Segment with which the summed speech time … reaches the next multiple of 5 s; a Segment that crosses several multiples yields one Tick“) | 1 | `services/detection/src/turns/tick-plan.test.ts` („createTickPlan: one Tick per 5 s of speech (AC8)“, 8 `it`-Aufrufe) | ✓ [Code-Auszug entfernt], 0 Tests |
| AC9 („exactly one final analysis per extractor … no length or word filter“) | 1 | `tick-plan.test.ts` („exactly one final analysis per Turn (AC9)“, 6) und `tick-scheduler.test.ts` („exactly one final analysis per extractor and Turn (AC9)“) | ✓ fehlendes Modul unter Test |
| AC10 („each receive every Tick of every Turn as their own trigger“) | 1 | `tick-scheduler.test.ts` („both extractors get every Tick (AC10)“) | ✓ [Code-Auszug entfernt], 0 Tests |
| AC11 („starts no call and increments that extractor's skipped-Tick counter … the next call … carries every Segment not yet sent“) | 1 | `tick-scheduler.test.ts` („a Tick during a call of the same extractor for the same Turn is skipped (AC11)“, 3) | ✓ dito |
| AC12 („A final analysis … is never skipped and not counted: it starts when that call returns“) | 1 | `tick-scheduler.test.ts` („the final analysis is never skipped (AC12)“, 2) | ✓ dito |
| AC13 („never two calls of the same extractor for the same Turn in flight at once; a call that returns at exactly the time a Tick falls due counts as returned“) | 1 | `tick-scheduler.test.ts` („never two calls of one extractor for one Turn at once (AC13, negative)“, 4) | ✓ dito |
| AC14 („no Segment beyond those already sent … starts no call and is not counted“) | 1 | `tick-scheduler.test.ts` („a Tick without a new Segment starts nothing (AC14, negative)“, 2) | ✓ dito |
| AC15 („every skipped Tick writes one log event `tick.skipped` with Session id, extractor and Turn id and no Transcript text“) | 1 | `tick-scheduler.test.ts` („skipped Ticks are counted and logged per extractor (AC15)“, 4) | ✓ dito |
| AC17 („the Segments sent over all calls are exactly the Turn's Segments, each once and in order“) | 1 | `tick-scheduler.property.test.ts` („Tick plan and skip rule on any seam sequence (AC17)“, 3 Eigenschaften) | ✓ dito (Modul vor fast-check importiert) |
| AC9 bis AC15 als Invarianten | 1 | `tick-scheduler.property.test.ts` („the skip rule as invariants (AC9 to AC15)“, 4 Eigenschaften) | ✓ dito |
| AC16 („the same input always yields the same Turns, Ticks and counts; shifting all times …“) | 1 | `tick-scheduler.property.test.ts` („Ticks and counts are a function of the input (AC16)“, 2 Eigenschaften) | ✓ dito |
| Nachtrag P2 (Turn genau auf einem Vielfachen, dann weiter) | 1 | `tick-plan.addendum.test.ts` (3 Fälle) | Manifest: „pending: main session“ |
| Nachtrag S7, P12 mit F1, F2 | 1 | `tick-scheduler.addendum.test.ts` (7 Fälle; die zwei F2-Fälle waren laut Nachtrag gegen den Code vor `47326220` rot) | dito |
| Nachtrag-Entscheidung 3 mit F6, F7, F8 | 1 | `tick-scheduler.rethrow.test.ts` (8 Fälle) | dito; laut Nachtrag vor `3d864eb4` rot „for missing behaviour“ |

Stufe 1: `tick-plan.test.ts` (15 Fälle zur Laufzeit), `tick-scheduler.test.ts` (17), `tick-scheduler.property.test.ts` (9), aus dem Nachtrag 3 + 7 + 8; dazu der Implementer-Test `tick-scheduler.errors.test.ts` (11 Fälle, nicht im Manifest). Keine Stufe 2a bis 4 in Task 2 (2a mit `@ac-9`, `@ac-11`, `@ac-12`, `@ac-15` und AC18 kommen mit Task 3). Die drei ursprünglichen Dateien sind auf `48701d40` aus dem richtigen Grund rot (fehlendes Modul unter Test, 0 Tests; `tick-plan.ts` wird zuerst importiert, also auch auf einer Task-1-Basis richtig), `tools/classify_red_reason.py` stimmt zu, sha256 normalisiert im Manifest; Neuaufnahme steht aus.

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
