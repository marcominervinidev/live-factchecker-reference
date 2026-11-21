# PR #179: feat(contracts): claim event contract and detection stream envelope (#29 task 1)

**Geschlossen, nicht gemergt** · geschlossen am 16. November 2026 · **+1125 / −2** Zeilen in 15 Dateien · Branch `task/29-1a`

[← Alle Pull Requests](README.md) · [HTML-Fassung](179-claim-event-contract-and-detection-stream-envelo.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (neuer Vertrag ohne Verbraucher auf `main`; erst #163 und #29 Task 2 und 3 hängen daran) · Wirkradius: **örtlich** (`packages/contracts`) · Nutzen: **hoch** (ohne den Vertrag kann kein Claim-Ereignis geprüft werden)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #29 („T4: Claim Extractor stage 1: prompt assembly, validated output, Claim event on the detection stream“) · **Task:** 1 von 1, 1b, 2, 3 (Vertrag; Port und Mock folgen als Task 1b in #163) · **Urteile:** keine Abnahmefälle in Task 1 (die Abnahme von #29 hängt an Task 3)

## Für Marco: Review-Leitfaden

**Was und warum:** Der Vertrag für das Claim-Ereignis und die Hülle des Erkennungs-Streams, herausgelöst aus #163. Grund ist die Größenprüfung dort: „PR too large: 869 > 800. Split it: one task per PR.“ Du hast das Manifest dafür am 2026-11-05 entsperrt („Nummer 29 auch. Entsperrt. Manifest.“): Task 1 ist jetzt der Vertrag (zwei Testdateien in `packages/contracts`), Task 1b Port und Mock (drei Testdateien in `packages/providers`). Der Inhalt ist Datei für Datei derselbe wie auf `task/29-1`, den die Reviews Runde 1 bis 3 gesehen haben.

```text
packages/contracts/src/claim-event.ts        ClaimEvent, schemaVersion 1, Obergrenzen der Textfelder
packages/contracts/src/detection-event.ts    Hülle des Erkennungs-Streams (heute nur claim)
packages/contracts/json-schema/*.schema.json erzeugt
packages/contracts/src/testing/fixtures.ts   claimEventFixture, detectionEventFixture
docs/adr/0005-…                              Nachtrag 2026-11-05 mit der Feldliste
.claude/frozen/29.json                       Manifest von Tor 1, Task 1 geteilt in 1 und 1b
```

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] **1. Drei Auslegungen des Implementierers zum Vertrag bestätigen?** Empfehlung: ja zu allen drei.

**Abweichungen vom Ticket:** Das Ticket sah Task 1 als einen PR; er kommt in zwei (Größenprüfung, deine Entsperrung).

<details><summary><b>Belegt durch</b></summary>

**Belegt durch** (`.claude/frozen/29.json`, `tasks.1`): `claim-event.test.ts`, `detection-event.test.ts`, rot auf der Basis („red for the right reason: missing module ./claim-event.ts“, ebenso `./detection-event.ts`), grün danach. Dazu nicht eingefroren: `claim-event.limits.test.ts` (neun Fälle zu C8), `shared-rules.test.ts` (drei Fälle zu C9).

*[Abschnitt entfernt: Code-Rundgang]*

</details>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
