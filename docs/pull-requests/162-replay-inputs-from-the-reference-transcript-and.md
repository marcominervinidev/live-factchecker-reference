# PR #162: feat(inputs): replay Inputs from the reference transcript and the STT recording (#27 task 2)

**Gemergt** · gemergt am 5. November 2026 · **+1990 / −2** Zeilen in 23 Dateien · Branch `task/27-2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](162-replay-inputs-from-the-reference-transcript-and.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (neues Paket `@lfc/inputs` ohne Verbraucher auf `main`; erst #28 Task 3 und T8 #34 (privates Repo) „Measurement path: the TypeScript pipeline as a harness arm“ hängen daran) · Wirkradius: **örtlich** · Nutzen: **hoch** (Replay-Inputs sind die Messgrundlage von Inkrement 1)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #27 („T2: Segment seam and Session: segment contract, Session in no-disk Redis, replay Inputs“) · **Task:** 2 von 3 · **Urteile:** keine Abnahmefälle in Task 2 (die Abnahme von #27 hängt an Task 3, gemergt in #141)

## Für Marco: Review-Leitfaden

**Was und warum:** Das neue Paket `@lfc/inputs` liefert die beiden Replay-Inputs aus dem Ticket: das Referenz-Transkript eines Golden-Set-Ausschnitts und den STT-Mitschnitt `mitschnitt-1` mit dem Deepgram-Segment-Adapter, beide als Portierung des Harness (`evals/src/harness/turns.py`, `mitschnitt.py`) und beide auf einer simulierten Uhr (AC18: „Both replay Inputs emit Segments on a simulated clock: in order of `finalizedAt`“). Jedes Segment geht durch den Segment-Vertrag aus #136; Sprechernamen stehen nur neben den Segmenten (AC15: „beside the Segments, never inside them“).

```text
packages/inputs/src/
  segments.ts              Segment bauen, gegen @lfc/contracts prüfen
  reference-transcript.ts  Referenz-Transkript → Segmente + Label→Name (Port build_segments)
  stt-recording.ts         mitschnitt-1 lesen, Deepgram-Finals → Segmente, Diagnosezähler (Port read_mitschnitt, deepgram_segments)
  replay.ts                ein Segment je Abruf, kein Timer
  index.ts                 referenceTranscriptInput, sttRecordingInput
tests/fixtures/golden-window.mjs   Fenster eines Golden-Set-Ausschnitts als Referenz, nie kopiert (eingefroren)
```

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. W1: AC18 („in order of `finalizedAt`“) und AC14 („ids ascending in time order“, Harness sortiert nach [Code-Auszug entfernt]) widersprechen sich beim Referenz-Transkript.**
- [x] **2. 529 Produktionszeilen (mit `src/testing/golden.ts`) (Warnung ab 400, Sperre ab 800): ein PR?**
- [ ] **3. Fallow-Ausnahme für eingefrorene Fixture-Helfer bestätigen?** Empfehlung: bestätigen.

**Abweichungen vom Ticket:** W1 (oben, entschieden (a), im README als Abweichung von AC18 benannt); sonst keine über die im README genannten, entschiedenen hinaus.

<details><summary><b>Belegt durch</b></summary>

**Belegt durch** (`.claude/frozen/27.json`, `tasks.2`): `reference-transcript.test.ts` (25 Fälle, AC14, AC15), `stt-recording.test.ts` (18, AC16, AC17), `replay.test.ts` (10, AC18), alle rot auf der Basis, grün danach. Dazu nicht eingefroren `harness-fallbacks.test.ts` (26 Fälle aus Review W2 bis W4).

*[Abschnitt entfernt: Code-Rundgang]*

</details>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
