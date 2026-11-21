# PR #143: docs(docs): research finding on LLM tracing with Phoenix, OpenTelemetry and OpenInference (#64)

**Gemergt** · gemergt am 3. November 2026 · **+260 / −0** Zeilen in 2 Dateien · Branch `research/llm-tracing-phoenix`

[← Alle Pull Requests](README.md) · [HTML-Fassung](143-research-finding-on-llm-tracing-with-phoenix-ope.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (ein Research-Befund, keine Regel, kein Code) · Wirkradius: **örtlich** · Nutzen: **mittel** (Grundlage für die Tracing-Entscheidung in allen Projekten)
> **Empfohlene Review-Tiefe:** Kurzfazit und Einsatzregel lesen

**Ticket:** #64 (privates Repo) („LLM-Tracing für alle Projekte: Phoenix, OpenTelemetry und OpenInference, Einsatzregel und Standard“), Lieferung laut Ticket: „Research-Befund `docs/research/llm-tracing-phoenix.md` … mit Quellen, Abrufdatum, Kurzfazit und Einsatzregel“.

## Für Marco: Review-Leitfaden

**Was und warum:** Der Befund beantwortet die neun Fragen des Tickets mit Quellen vom 2026-11-03. Kern: Betrieb läuft überall inhaltsfrei über OpenTelemetry an Grafana; LLM-Qualität (Prompts, Antworten, Evals) geht an ein lokales Phoenix, nur beim Entwickeln, in Evals und bei Coding-Agenten. In v2-Produktion kein Phoenix, solange Prompts Gesprächsinhalt tragen, weil `docs/spec/datenschutz.md` Abschnitt 2 sagt: „Nie auf Platte: Audio, Transkript …“.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

**Deine Entscheidungen:**

- [x] Einsatzregel so annehmen? Empfehlung: ja.
- [x] Harbor als eigenes Ticket anlegen? Empfehlung: ja, für Coding- und Playwright-Agenten, nicht für die Erkennung.

**Abweichungen vom Ticket:** Die Folge-Issues Issue 1 im privaten Blaupausen-Repo und `Playwright#1` sind noch nicht aktualisiert; das folgt nach deiner Entscheidung zur Einsatzregel.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
