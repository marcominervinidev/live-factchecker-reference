# PR #136: feat(contracts): segment contract, schemaVersion 1, in Zod with a generated JSON Schema

**Gemergt** · gemergt am 3. November 2026 · **+1595 / −13** Zeilen in 24 Dateien · Branch `task/27-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](136-segment-contract-schemaversion-1-in-zod-with-a-g.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (erster Vertrag in `packages/contracts`; das Segment wird mit dem Device Mode öffentlich, ADR 0005/0010; heute liest ihn noch niemand, Task 2 und 3 bauen darauf) · Wirkradius: **dienstübergreifend** (Inputs in Task 2, Erkennungsdienst in Task 3, später der Python-Harness über das JSON-Artefakt) · Nutzen: **hoch** (Segment-Naht von Inkrement 1; T3 und T8 bauen auf ihr auf)
> **Empfohlene Review-Tiefe:** `segment.ts` und `common.ts` Zeile für Zeile, sonst gezielt die genannten Stellen

**Ticket:** #27 · **Task:** 1 von 3 · **Urteile:** entfällt für Task 1 (AC1 bis AC4 liegen auf Stufe 1, kein Abnahmefall; Abnahmefall und Kanarienvogel `tests/acceptance/canaries/27.json` gehören zu Task 3)

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum** Der neue Workspace `packages/contracts` bringt den ersten Vertrag: `Segment` in Version 1, in Zod geschrieben (einzige Quelle, ADR 0012), dazu ein daraus erzeugtes JSON Schema für den Python-Harness, das ein Test an den Zod-Stand bindet. Er hält die Felder aus Inputs 4.1, die Regeln über mehrere Felder aus AC3, die Wortreihenfolge nach Variante (a) aus Tor 1 und die Obergrenzen aus dem Tor-1-Nachtrag. Die Regeln stehen im Nachtrag 2026-10-29 zu ADR 0005, das Format in ADR 0012.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. ESLint-Override für die eingefrorene `segment.test.ts` bestätigen?** Empfehlung: bestätigen.
- [x] **2. Nicht leere `sessionId` und `language` bestätigen oder streichen?** Empfehlung: bestätigen; eine leere Session-Id oder Sprache ist immer ein Fehler des Inputs.
- [x] [Sicherheitsdetail entfernt]
- [x] **4. Doku als Folge-Commit statt im Vertrags-Commit akzeptieren?** Empfehlung: akzeptieren; die Alternative wäre, die Prüfung so zu ändern, dass `docs/adr/` und `docs/spec/` im Vertrags-Commit erlaubt sind.

**Abweichungen vom Ticket:**

- Doku-Änderungen im Folge-Commit statt im Vertrags-Commit (Entscheidung 4).
- Neues ADR 0012 für das Format (Entscheidung vom 2026-10-28: „neues ADR oder Nachtrag“) neben dem Nachtrag zu ADR 0005 für die Regeln.
- Pfade über die Liste von Task 1 hinaus: `src/common.ts` (im Ticket unter Shape genannt), `scripts/generate-json-schema.ts`, `json-schema/`, `stryker.config.mjs`, `vitest.config.ts`, `tsconfig.json`, `package.json`, `eslint.config.mjs`, `.prettierignore`, `docs/spec/inputs.md`, `docs/architecture.md`, `.claude/rules/contracts.md`.
- Tor-1-Nachtrag vom 2026-10-29: neue eingefrorene Datei `segment.limits.test.ts` (58 Fälle), dazu Obergrenzen im Vertrag; `w` darf leer sein, weil [Code-Auszug entfernt] keine Quelle hatte.
- [Kontodetail entfernt] Die Rotläufe sind auf der Ersatzbasis `678a0b8` (task/25-3) aufgenommen und werden nach dem Merge von #25 auf `main` neu aufgenommen. Die Commit-Hashes in diesem Text sind die nach dem Rebase auf `main` 22f938f9 am 2026-11-02.
- Die Nachricht von `48cdb1ac` behauptet „Behaviour of Segment unchanged“; das stimmte nicht (bei einem unbekannten Feld liefen die Regeln über mehrere Felder nicht mehr). Behoben und richtiggestellt in `79b87102`.

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC1 gültiges Segment mit allen Feldern und nicht leerer Wortliste | 1 | `packages/contracts/src/segment.test.ts` („Segment accepts a valid Segment (AC1)“) | ✓ fehlendes Modul `./segment.ts` |
| AC2 unbekanntes, fehlendes oder falsch typisiertes Feld, je Feld ein Fall | 1 | `segment.test.ts` („Segment rejects a missing, unknown or wrongly typed field (AC2)“) | ✓ fehlendes Modul `./segment.ts` |
| AC3 `start`/`end` aus den Wörtern, Wort endet vor Start, Wortreihenfolge, `finalizedAt` vor `end` | 1 | `segment.test.ts` („Segment rejects inconsistent times (AC3)“) | ✓ fehlendes Modul `./segment.ts` |
| AC3 Wortreihenfolge mit drei und mehr Wörtern (Tor-1-Nachtrag, Reviewer m4) | 1 | `packages/contracts/src/segment.limits.test.ts` („Segment word order with three and more words“, fast-check für 3 bis 20 Wörter) | ✓ fehlendes Modul `./segment.ts` (vom Testdesigner simuliert) |
| AC4 Name als `speaker`, falsche `id`, Feld `overlap` | 1 | `segment.test.ts` („Segment rejects a name as speaker, a malformed id and an overlap field (AC4)“) | ✓ fehlendes Modul `./segment.ts` |
| AC4 Muster an beiden Enden verankert (Tor-1-Nachtrag) | 1 | `segment.limits.test.ts` („Segment patterns are anchored at both ends“) | ✓ fehlendes Modul `./segment.ts` (simuliert) |
| Obergrenzen v1 auf beiden Seiten, leeres `w` (Tor-1-Nachtrag) | 1 | `segment.limits.test.ts` („Segment upper bounds“) | ✓ fehlendes Modul `./segment.ts` (simuliert) |
| Angriffseingaben ohne Schaden, kein Echo des abgewiesenen Werts | 1 | `segment.limits.test.ts` („Segment rejects hostile JSON input without harm“, „Segment rejections never echo the rejected value“) | ✓ fehlendes Modul `./segment.ts` (simuliert) |
| JSON-Roundtrip und Eigenschaften (Skill `new-contract`, Schritt 5) | 1 | `segment.test.ts` („Segment survives a JSON round trip“, „Segment properties (fast-check)“) | ✓ fehlendes Modul `./segment.ts` |
| Entscheidung 2026-10-28: erzeugtes JSON Schema passt zum Zod-Stand | 1 | `packages/contracts/src/json-schema.test.ts` („generated JSON Schema artifacts are up to date“, „the Segment artifact carries the contract a reader without Zod relies on“) | ✓ fehlendes Modul `../scripts/generate-json-schema.ts` |

Alle Fälle von Task 1 liegen auf Stufe 1; der Vertrag hat keine Route und kein Dienstverhalten. Rotläufe: `segment.test.ts` und `json-schema.test.ts` auf `678a0b8` aufgenommen (sha256 im Manifest, zwei Läufe mit gleichem Hash), `segment.limits.test.ts` vom Testdesigner auf einer Kopie ohne `src/segment.ts` simuliert. Alle drei werden auf `main` nach #25 neu aufgenommen (Richtlinie F1 Option b); `tools/classify_red_reason.py` stimmt jeweils zu.

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
