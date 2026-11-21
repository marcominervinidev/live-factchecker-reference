# PR #13: docs(docs): bring the planning documents into this repo (plan #65)

**Gemergt** · gemergt am 25. Oktober 2026 · **+15419 / −252** Zeilen in 101 Dateien · Branch `docs/plan-nach-v2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](013-bring-the-planning-documents-into-this-repo-plan.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (nur Dokumente und Zeiger; ein Check entfällt) · Wirkradius: **System** (jede Session liest ab jetzt hier statt im Planungsrepo) · Nutzen: **hoch** (eine Quelle für Glossar, ADRs, Specs)
> **Empfohlene Review-Tiefe:** gezielt CLAUDE.md und ADR 0011 Nachtrag

**Ticket:** #124 (privates Repo) · **Urteile:** kein Abnahmelauf

## Für Marco: Review-Leitfaden

**Was und warum:** Deine Entscheidung vom 25.10.: die Planungsdokumente ziehen jetzt hierher, das Planungsrepo behält nur die Wayfinder-Issues. Commit 1 kopiert `CONTEXT.md` an die Wurzel, die ADRs 0001 bis 0011 (eine Reihe, Umsetzungs-ADRs zählen ab 0012), die Architektur-Specs nach `docs/spec/`, die sechs Prozess-Specs als Entscheidungsstand nach `docs/spec/process/` (verbindlich bleibt `docs/process/`), dazu `docs/research/`, `docs/schaubilder/`, `docs/architecture.md`, `docs/notes/`. Commit 2 stellt alle Zeiger um, entfernt `tools/check_plan_sync.py` samt Test und lefthook-Job und schreibt die Entscheidung als Nachtrag in ADR 0011.

```text
CONTEXT.md                 Glossar (Wurzel); GLOSSARY.md zeigt darauf
docs/adr/0001..0011        Produkt- und Prozess-ADRs, eine Reihe
docs/spec/*.md             Architektur-Specs
docs/spec/process/*.md     Entscheidungsstand der Prozess-Specs, README erklärt den Rang
docs/research/ (28)        Research-Befunde mit Index
docs/schaubilder/ (18)     Entscheidungsseiten als HTML
docs/architecture.md       Bild der ADRs
```

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
