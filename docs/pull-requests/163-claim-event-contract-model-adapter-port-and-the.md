# PR #163: feat(contracts): claim event contract, model adapter port and the claim extractor mock (#29 task 1)

**Geschlossen, nicht gemergt** · geschlossen am 16. November 2026 · **+3209 / −2** Zeilen in 31 Dateien · Branch `task/29-1`

[← Alle Pull Requests](README.md) · [HTML-Fassung](163-claim-event-contract-model-adapter-port-and-the.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (Herleitung der PR-Vorlage: „nicht revertibel = Verträge/Schema …“: Claim-Event und Hülle des Erkennungsstroms sind neue Verträge mit `schemaVersion` 1, auf denen T4b bis T8 aufbauen; Ticket #29, Risk: „one-way for the Claim event and envelope schema and the stream layout in Redis“) · Wirkradius: **dienstübergreifend** (`packages/contracts`, neues Paket `packages/providers`; noch kein Verbraucher auf `main`) · Nutzen: **hoch** (Port, den T4b, T5, T6 und T7 unverändert nutzen: „This is the port T4b, T5, T6 and T7 use unchanged“)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #29 („T4: Claim Extractor stage 1: prompt assembly, validated output, Claim event on the detection stream“) · **Task:** 1 von 3 · **Urteile:** keine Abnahmefälle in Task 1 (die Abnahme von #29 hängt an Task 3: `tests/acceptance/features/29/claim-events.feature`)

## Für Marco: Review-Leitfaden

**Was und warum:** Task 1 legt die drei Dinge an, auf denen der Claim Extractor und alle späteren Modellrollen stehen: den Vertrag des Claim-Events samt Hülle des Erkennungsstroms (`@lfc/contracts`, Zod mit erzeugtem JSON Schema nach ADR 0012), den Modelladapter-Port mit `callValidated` (Wiederholung nur bei „kein JSON, Schemaverstoß oder Adapterfehler“, Tor-1-Frage 1) und den Mock-Adapter, der im Replay die Erwartungen des Golden Set liefert (neues Paket `@lfc/providers`).

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] **1. 716 Produktionszeilen (Warnung ab 400, Sperre ab 800): ein PR?** Empfehlung: ein PR; Vertrag ohne Port wäre nicht prüfbar, Mock ohne Port nicht lauffähig.
- [ ] **2. Vier Auslegungen des Implementierers bestätigen?** Empfehlung: ja zu allen vier.
- [x] C6: Vertragsprüfung rot („d878b34f names ADR 0005, which this change set does not add or change under docs/adr/“) → Nachtrag 2026-11-05 zu ADR 0005 (`83bc1a14`), Prüfung unverändert, jetzt grün.
- [x] C7: `cc3a2d45` (Prettier- und Lint-Ausnahme für die eingefrorenen Tests) angenommen.
- [x] C8: Obergrenzen für die Textfelder (`46155a79`, neun Fälle in `claim-event.limits.test.ts`).
- [x] C9: gemeinsame Regeln an einer Stelle (`1ec4b535`, `Segment.shape.*`, drei Identitätsfälle in `shared-rules.test.ts`).
- [x] C10: Versionsregel der Hülle dokumentiert (`26e55c56`).
- [x] C11: Abbruch vor dem ersten Versuch endet als `fatal` mit [Code-Auszug entfernt].
- [x] C12: Verstoß mit unbekanntem Index zählt als Verstoß der Hülle und wird wiederholt (`7d5ad16b`; AC9: „belongs to no single Claim or Candidate“).
- [x] C13: Stryker mit [Code-Auszug entfernt] (`294032e1`); voller Mutationslauf im Nachtlauf.

**Abweichungen vom Ticket:** Produktionsumfang (Entscheidung 1); ADR-0005-Nachtrag statt „No further ADR beyond the ADR 0005 addendum“ (Entscheidung C6, weil die Vertragsprüfung ein geändertes ADR im Änderungssatz verlangt); Mock vergibt Claim-Ids nach Startzeit wie der Harness (Review W9, `2565d105`), die Erwartungen verlangen dafür ein numerisches `start` (alle 316 Labels in 22 Dateien erfüllen das).

<details><summary><b>Belegt durch</b></summary>

**Belegt durch** (`.claude/frozen/29.json`, `tasks.1`, alle rot auf der Basis „missing module“, grün danach): `claim-event.test.ts` (57 Fälle, Claim-Event-Regeln, Tor-1-Frage 8), `detection-event.test.ts` (15, Hülle), `call-validated.test.ts` (AC9, AC10, AC18), `call-validated.elements.test.ts` (Tor-1-Frage 1: „contract violation per element; repeat only for no JSON, schema violation or adapter error“), `mock-claim-extractor.test.ts` (Mock-Format, Tor-1-Frage 15: „mock token values stay free“). Nicht eingefroren, vom Implementierer: `claim-event.limits.test.ts` (9), `shared-rules.test.ts` (3), `call-validated.internals.test.ts` (12), `mock-claim-extractor.internals.test.ts` (13); jeder Fall lief vor seinem Fix rot.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

</details>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
