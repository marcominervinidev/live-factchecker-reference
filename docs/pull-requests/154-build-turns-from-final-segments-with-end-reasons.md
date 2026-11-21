# PR #154: feat(detection): build Turns from final Segments, with end reasons and knowable end times

**Gemergt** · gemergt am 5. November 2026 · **+2056 / −4** Zeilen in 13 Dateien · Branch `task/28-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](154-build-turns-from-final-segments-with-end-reasons.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (zweiseitig: kein Vertrag, kein Schema, keine Daten, kein nach außen sichtbares Verhalten; der Builder ist nirgends verdrahtet, laut Tor 1 vom 2026-10-29 gilt „createSessionTurns stays unwired; #29 task 3 adds the wiring into the Session route and the end-of-input signal“, `.claude/frozen/28.json` `ownerDecisions`) · Wirkradius: **örtlich** (ein neues Modul `services/detection/src/turns/`, dazu ein README-Absatz und ein Satz im Purpose, eine Zeile in `.claude/rules/pipeline.md` und der Ausschluss `!src/testing/**` in `services/detection/stryker.config.mjs`, der nur den nächtlichen Mutationslauf des Dienstes betrifft) · Nutzen: **hoch** (T4 #29 „Claim Extractor stage 1“ und T6 #32 „Topic Extractor: tag list per Session, call per Tick, Topic event“ bauen auf den Turns und den Ticks aus Task 2 auf)
> **Empfohlene Review-Tiefe:** `turn-builder.ts` (zurückgehaltener Lauf mit Zählgrenze, Einwurf-Entscheidung) Zeile für Zeile, sonst gezielt die genannten Stellen

**Ticket:** #28 („T3: Turn building and Tick plan“) · **Task:** 1 von 3 · **Urteile:** entfällt. #28 hat auf diesem Branch keinen Abnahmefall: `tests/acceptance/features/` enthält nur `25` und `27`, der Fall `tests/acceptance/features/28/turn-building.feature` kommt laut Manifest mit Task 3; also kein Abnahmelauf und kein Richter. Dein Beleg für T3 ist nach AC18 („The owner's evidence for T3 at gate 2 is the stage-2a run (Turns, Ticks and skip counters on the Golden Set window) quoted in the PR“) der Stufe-2a-Lauf von Task 3.

## Für Marco: Review-Leitfaden

**Was und warum** Der Erkennungsdienst bekommt einen reinen, inkrementellen Turn-Builder: Er nimmt finale Segmente in Nahtreihenfolge (`push`) und das Ende des Inputs (`end`) und meldet, welcher Turn sich öffnet, welches Segment in welchen Turn kommt und wann und warum ein Turn endet (Pause 3 s, Höchstlänge 180 s, Sprecherwechsel, Einwurf unter 2 s mit Überlappung, Ende des Inputs). Zugehörigkeit und Endgründe sind die von `build_turns` im Harness (Audiomodus); weil der Builder nicht vorausschaut, fällt jede Entscheidung erst mit dem Segment, das sie beweist, und `endKnownAt` ist das größte bis dahin gesehene `finalizedAt` (erste Annahme des Tickets: „a Turn's end is known at the harness time or at the `finalizedAt` of the Segment that proves the decision (or the end of Input), whichever is later (AC7)“). Ein Lauf des anderen Sprechers, der noch ein Einwurf sein kann, wird zurückgehalten, bis er entschieden ist, höchstens 200 Segmente lang (`maxHeldSegments`, deine Entscheidung vom 2026-11-03); so wandert nie ein Segment, und nichts wird an einen Turn gehängt, dessen Ende schon bekannt ist.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. Architektur: Wo steht die Regel „ein Ende ist erst mit dem beweisenden Segment bekannt“?** Empfehlung: ja.
- [x] **2. Architektur: Turn-Zustand je Session nur im Prozess, Wiederaufbau nach einem Neustart für Inkrement 1 bewusst offen?** Empfehlung: ja, Hinweis in #29.

**Abweichungen vom Ticket:**

- 281 Produktionszeilen statt „About 150 production lines“ ([Code-Auszug entfernt]: `turn-builder.ts` 229, `types.ts` 46, `stryker.config.mjs` 6); die Zählgrenze brachte 30 dazu.
- Zählgrenze: ein zurückgehaltener Lauf mit mehr als 200 Segmenten ist kein Einwurf, auch wenn er unter 2 s bleibt; benannte Abweichung von AC4 („… lasts under 2 s and is followed by the first Speaker again within 3 s … is an interjection“) nur bei feindlichem Input, nach deiner Entscheidung 1 vom 2026-11-03. Das Manifest hält in `followUp` fest: „Re-record ticketSha256 once the ticket text gets the sentences of the 2026-10-30 decisions (count cap as a named deviation from AC4 for hostile Input, rethrow, F1, F2, F6)“; der Tickettext ist noch nicht ergänzt.
- Das Ticket nennt unter Shape ein eigenes Event („it emits Turn opened, Segment appended, interjection and Turn ended“). Das an Tor 1 eingefrorene Interface hat drei Arten (`turn-opened`, `segment-appended`, `turn-ended`); ein Einwurf ist ein Turn mit [Code-Auszug entfernt] und Endgrund `interjection`.
- Zeiten: `endKnownAt` ist bei `pause`, `max_length`, Überlappung und Einwurf später als im Harness (erste Annahme des Tickets, oben zitiert); die Abschlussanalyse eines Einwurfs fällt auf die Rückkehr des ersten Sprechers (Tor 1, 2026-10-29: „15 vs harness audio mode 10: named deviation for T8/T9“). Zugehörigkeit und Endgründe sind identisch.
- `services/detection/package.json` bleibt unverändert, obwohl `taskNotes.1` es nennt: `@lfc/contracts` und `fast-check` sind seit #27 („T2: Segment seam and Session“) auf main.
- Pfade über die Liste von Task 1 hinaus: `services/detection/README.md` (Abschnitt Turns, Satz im Purpose), `.claude/rules/pipeline.md` und `services/detection/stryker.config.mjs` (`!src/testing/**`: der eingefrorene Helfer ist Testcode, im lokalen Lauf 210 von 952 Mutanten; so schon in `contracts` und `service-kit`); dazu die Implementer-Tests `turn-builder.guard.test.ts` und `turn-builder.ids.test.ts`.
- Rotläufe: Das Manifest führt die Rotläufe von `turn-builder.test.ts` und `turn-builder.property.test.ts` weiter auf der Ersatzbasis `48701d40` (task/27-1), die der zwei Nachtragsdateien mit [Code-Auszug entfernt]. Eine Probe von `tools/check_red_before_green.sh` am 2026-11-03 um 08:06 gegen das damalige `origin/main` zeigt alle vier Dateien rot aus dem richtigen Grund („red for the right reason: missing module ./turn-builder.ts“), vor dem letzten Rebase auf #135 und #141. Den Beleg im PR liefert der CI-Job „red before green“: er läuft die eingefrorenen Dateien auf main selbst; der Manifest-Eintrag zählt nur für eine Basis ohne `pnpm-lock`.
- Nachgezogen am 2026-11-03: der Commit-Text von `bfe7f4d8` sagt jetzt „Owner decision 1 of 2026-10-30, approved on 2026-11-03“ (statt „Pending owner decision … Drop this commit on a ‚no'“), und das doppelte Datum in `services/detection/README.md` ist behoben, jetzt „owner decision 1 of 2026-11-03“ (in `95fcbdec` eingefaltet).
- Branch: auf `origin/main` `de839423` rebased (2026-11-03; main enthält #135 „model call record with one log line, one metric and the Session counter“ und #141 „accept Segments into Sessions held in the no-disk Redis for 15 minutes“), ohne Konflikt. Task 2 öffnet gleichzeitig als PR mit Basis `task/28-1`.

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC1 („a gap of exactly 3 s or more ends the Turn with end reason `pause`“) | 1 | `services/detection/src/turns/turn-builder.test.ts` („createTurnBuilder: a pause of 3 s ends a Turn (AC1)“) | ✓ [Code-Auszug entfernt], 0 Tests |
| AC2 („a Turn of exactly 180 s stays one Turn“, länger endet mit `max_length`) | 1 | `turn-builder.test.ts` („a Turn is at most 180 s long (AC2)“) | ✓ dito |
| AC3 („A Segment of another Speaker that does not overlap the Turn ends the Turn with end reason `speaker_change`“) | 1 | `turn-builder.test.ts` („a Speaker change ends a Turn (AC3)“) | ✓ dito |
| AC4 (Einwurf: „starts before the end of the ongoing Turn, lasts under 2 s and is followed by the first Speaker again within 3 s“) | 1 | `turn-builder.test.ts` („a short overlapping interjection does not end the Turn (AC4)“) | ✓ dito |
| AC5 („… is no interjection: the ongoing Turn ends with `speaker_change`“) | 1 | `turn-builder.test.ts` („speech that is no interjection ends the Turn (AC5, negative)“) | ✓ dito |
| AC6 („At the end of the Input the open Turn ends with end reason `stream_end`“) | 1 | `turn-builder.test.ts` („the end of the Input ends the open Turn (AC6)“) | ✓ dito |
| AC7 („A Segment is never appended to a Turn whose end is known, and a Segment once in a Turn never changes or moves“) | 1 | `turn-builder.test.ts` („a Turn ends when its end can be known, never earlier (AC7)“, 8 Fälle) und `turn-builder.property.test.ts` („Turn building reports a Turn’s end only when it can be known (AC7)“, 5 Eigenschaften) | ✓ dito (Property-Datei: Modul vor fast-check importiert) |
| AC16 („Every Segment belongs to exactly one Turn; every Turn has exactly one Speaker …“) | 1 | `turn-builder.property.test.ts` („Turn building on any seam sequence (AC16)“, 5 Eigenschaften) | ✓ dito |
| AC1, AC2, AC4 als Eigenschaften | 1 | `turn-builder.property.test.ts` („Turn building keeps the rules of AC1, AC2 and AC4 on any seam sequence“, 3 Eigenschaften) | ✓ dito |
| Nachtrag: Testlücke (a) Momentaufnahme je Event, (b) `max_length` nach einem Einwurf | 1 | `turn-builder.addendum.test.ts` (7 Fälle) | Manifest: „pending: main session“; Probe 2026-11-03 08:06: rot, „missing module ./turn-builder.ts“ |
| Nachtrag-Entscheidung 1 (Zählgrenze, AC3, AC4, AC5, AC7) | 1 | `turn-builder.held-cap.test.ts` (17 Fälle zur Laufzeit, 9 `it`-Aufrufe) | dito |

Stufe 1: 36 Fälle in `turn-builder.test.ts`, 13 Eigenschaften, 7 plus 17 Fälle aus dem Nachtrag; keine Stufe 2a bis 4 in Task 1 (AC8 bis AC15 und AC17 gehören zu Task 2, der 2a-Lauf und AC18 zu Task 3). Die zwei ursprünglichen Dateien sind auf `48701d40` aus dem richtigen Grund rot (fehlendes Modul unter Test, 0 Tests), `tools/classify_red_reason.py` stimmt zu, sha256 normalisiert im Manifest (Hauptsession, 2026-10-29); Neuaufnahme auf `main` steht aus.

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
