# PR #243: feat(detection)!: Wochen-PR 2026-W47, Verifier, Topic Extractor, Claim-Extractor-Verdrahtung

**Gemergt** · gemergt am 21. November 2026 · **+16818 / −243** Zeilen in 146 Dateien · Branch `week/2026-w47`

[← Alle Pull Requests](README.md) · [HTML-Fassung](243-wochen-pr-2026-w47-verifier-topic-extractor-clai.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **revertibel** (der Umschlag des Detection-Streams geht auf `schemaVersion` 2, aber ihn liest bisher nur der Erkennungsdienst selbst; Hooks, Gates und der Caddy-Pin lassen sich zurücknehmen) · Wirkradius: **System** · Nutzen: **hoch** (Verifier und Topic Extractor laufen, der Claim Extractor ist bis zum Stream verdrahtet, die abgelaufene Trivy-Ausnahme ist weg)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Wochen-PR 2026-W47.** Er sammelt die Tasks, die vom 2026-11-18 bis 2026-11-21 lokal geprüft und per Fast-Forward auf `week/2026-w47` gelegt wurden: 111 Commits, 146 Dateien, +16.818/−243 Zeilen. `origin/main` (`32ac8ec0`) ist Vorfahre von `738f925f`; `main` lässt sich also ohne Konflikt vorspulen. Grundlage ist deine Festlegung vom 2026-11-05: „wir haben jetzt einen Wochenbranch, auf den gehen die einzelnen Unterbranches dann drauf und der geht dann einmal in die Woche, wenn ein Meilenstein geschafft ist, geht denn der nach GitHub.“ Den Push hast du am 2026-11-21 nach dem grünen `ci-local` freigegeben („ja“). Die Retro KW 47 lief vorher.

Weil die GitHub-Checks in dieser Woche nicht anliefen, hat der Owner den Wochen-PR ausnahmsweise selbst per Fast-Forward gemergt; der Beleg ist der lokale CI-Lauf (`make ci-local`).

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum:** Der Erkennungsdienst bekommt drei Teile:

1. Der Claim Extractor ist in Session, Detection-Stream, Logs und Stufe 2a verdrahtet: #29 („T4: Claim Extractor stage 1: prompt assembly, validated output, Claim event on the detection stream“), Task 3.
2. Der Verifier prüft jeden Claim, bevor er als Event rausgeht: #30 („T4b: Verifier before the Card“), Tasks 1 bis 3 plus deine Option A. Die Frage war: „Session-Ende verwirft Claim ohne Event: A jetzt fixen empfohlen, B bis T7 lassen“. Deine Antwort vom 2026-11-20, 18:33: „offen bei mir: alle wie du empfohlen hast“.
3. Der Topic Extractor erzeugt Topic-Events: #32 („T6: Topic Extractor: tag list per Session, call per Tick, Topic event“). Dafür steigt der Stream-Umschlag auf `schemaVersion` 2.

Dazu kommt das Arbeitssystem:

- [Sicherheitsdetail entfernt]
- Unit-Job im Pre-commit: #216, ein Platzhalter-Issue mit Titel „rr“ und ohne Body.
- [Sicherheitsdetail entfernt]
- `make` in der Toolbox: #199 („44-15: Toolbox: make in the toolbox image, so the tool tests of make ci-local run“).
- Evals-Härtung: #186 („Harness: `last_word_end` takes the first occurrence of the wording that covers exactly the named Segments“) und #201 („Evals harness and tools: out-of-range run parameters and untrusted tool inputs end with a clear error“).
- [Sicherheitsdetail entfernt]
- Caddy-Update: #218 („Edge: the edge runs caddy:2.11.9-alpine and no Trivy exception is in force“).

*[Code-Auszug entfernt]*

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **Merge durch den Owner per Fast-Forward (Empfehlung).** [Ablauf entfernt]
- [x] **[Code-Auszug entfernt] rot** Empfehlung: hinnehmen.
- [x] **Die zwei Unterdrückungen bestätigen** Empfehlung: bestätigen.
- [x] **Nach dem Merge schließen.**

**Abweichungen vom Ticket:**

- #30: AC17 gilt zusätzlich für einen Adapter, der auf den Abbruch mit Fehler antwortet; deine Entscheidung vom 2026-11-20: „AC17-Fix in #30“. Das Session-Ende wartet nach Option A. Dafür hat ein Tor-1-Nachtrag zwei Testdateien ins Manifest gebracht.
- #30 Task 3: Der Implementierer hat eine Testdatei selbst geschrieben. Das widerspricht `CLAUDE.md`: „Whoever writes code does not write its tests“. Der Testdesigner hat sie in `b0180f0e` übernommen und neu geschrieben.
- #29 Task 3: vier Owner-Entsperrungen im Manifest von #29. Für #161 kam eine Entsperrung im Manifest von #25 dazu (`35fbcbb5`).
- Ohne eigenes Issue: A1 und A4 (Briefing „Agenten-Lücken“ vom 2026-11-20, je Entscheidungsseite und dein „ja“), die Regeln in `CLAUDE.md` (`dbd872b9`, `0ab14c6e`, `f392015f`), das Projekt-README (`ff78b625`), Lessons und Synthese-Notiz.
- Nicht auf diesem Branch: der Skill-Patch von A4 und der A2-Patch für `.claude/agents`. Beide liegen als Skript bei dir.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
