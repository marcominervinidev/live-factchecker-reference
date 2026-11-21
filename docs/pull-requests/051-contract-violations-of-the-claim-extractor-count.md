# PR #51: docs(docs): contract violations of the claim extractor count per claim, not per response (plan #73)

**Gemergt** · gemergt am 28. Oktober 2026 · **+10 / −2** Zeilen in 2 Dateien · Branch `docs/vertrag-je-behauptung-v2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](051-contract-violations-of-the-claim-extractor-count.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> Ersetzt #85 (privates Repo) (gleicher Inhalt auf aktuellem main, ein Commit mit gültigem Scope).

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (nur Doku, aber eine Vertragsregel des Claim Extractors) · Wirkradius: **örtlich** (Eval-Harness, später die Erkennung) · Nutzen: **hoch** (beseitigt verlorene Ticks und Latenz über 20 s im Audiomodus)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #128 (privates Repo)

## Für Marco: Review-Leitfaden

**Was und warum:** Ein Vertragsverstoß des Claim Extractors verwirft künftig nur die betroffene Behauptung, nicht mehr die ganze Antwort. In den Probeläufen zu #128 (privates Repo) waren 13 von 24 Verwürfen Zitate aus einem früheren Turn desselben Sprechers; die gültigen Behauptungen gingen mit unter, und Treffer kamen bis zu 40 s zu spät. Du hast das am 2026-10-26 entschieden; der Harness setzt es auf `evals/audiomodus` schon um (Auslegung 32).

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Passt "alle Elemente verletzt: leer, ohne Wiederholung"?

**Abweichungen vom Ticket:** keine

🤖 Generated with [Claude Code](https://claude.com/claude-code)
