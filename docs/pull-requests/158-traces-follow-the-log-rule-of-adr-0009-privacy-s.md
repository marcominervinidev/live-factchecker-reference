# PR #158: docs(docs): traces follow the log rule of ADR 0009, privacy spec names traces (#64)

**Gemergt** · gemergt am 5. November 2026 · **+7 / −3** Zeilen in 3 Dateien · Branch `docs/tracing-datenschutz`

[← Alle Pull Requests](README.md) · [HTML-Fassung](158-traces-follow-the-log-rule-of-adr-0009-privacy-s.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (nur Doku, keine Code- oder Vertragsänderung) · Wirkradius: **örtlich** · Nutzen: **mittel** (Datenschutzregel deckt Traces ab, bevor T7 #33 (privates Repo) „Model adapter: Anthropic API behind the model port …“ Spans schreibt)
> **Empfohlene Review-Tiefe:** überfliegen

**Ticket:** #64 („LLM-Tracing für alle Projekte: Phoenix, OpenTelemetry und OpenInference, Einsatzregel und Standard“) · Folge-PR aus #143

## Für Marco: Review-Leitfaden

**Was und warum:** Deine Entscheidung in #143, bestätigt am 2026-11-04: „Einsatzregel so annehmen? Empfehlung: ja. Danach kommen die Folgen aus dem Entscheidungsvorschlag als eigene PRs: ein Nachtrag zu ADR 0009, dass die Log-Regel auch für Traces gilt, und in `datenschutz.md` „Nie in Logs und Traces“.“ Dieser PR ist genau diese Folge, wörtlich nach dem Entscheidungsvorschlag im Befund („Die Zeile „Logs und Metriken | …“ wird zu „Logs, Metriken und Traces“; der Satz „Nie in Logs: …“ wird zu „Nie in Logs und Traces: …“.“).

```text
ADR 0009       + Nachtrag 2026-11-04: Traces wie Logs (Inhalt nur lokal aus Golden-Set-/synthetischen Daten, nie aus Sessions)
datenschutz.md   „Logs und Metriken“ → „Logs, Metriken und Traces“; „Nie in Logs:“ → „Nie in Logs und Traces:“
architecture.md  Tabellenzeile gleichgezogen
```

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine; offen bleiben aus dem Entscheidungsvorschlag die Zusätze zu `docs/spec/process/tickets.md` (T1, T7) und `.claude/rules/evals.md` („Tracing nur als OTLP/JSON über `urllib`“), die kommen mit dem jeweiligen Ticket.

**Abweichungen vom Ticket:** keine

🤖 Generated with [Claude Code](https://claude.com/claude-code)
