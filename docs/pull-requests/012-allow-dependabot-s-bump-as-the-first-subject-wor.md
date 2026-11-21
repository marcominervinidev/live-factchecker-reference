# PR #12: ci(ci): allow Dependabot's Bump as the first subject word

**Gemergt** · gemergt am 25. Oktober 2026 · **+2 / −0** Zeilen in 1 Dateien · Branch `process/dependabot-title`

[← Alle Pull Requests](README.md) · [HTML-Fassung](012-allow-dependabot-s-bump-as-the-first-subject-wor.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (Commit-Check) · Nutzen: **mittel** (sonst ist jeder Dependabot-PR rot)

**Ticket:** Folge aus #126 (privates Repo) · **Urteile:** kein Abnahmelauf

## Für Marco: Review-Leitfaden

**Was und warum:** Der erste Dependabot-PR (#11) fällt durch [Code-Auszug entfernt], weil Dependabot seine Titel als [Code-Auszug entfernt] schreibt und der Commit-Check ein großes erstes Wort nur für Eigennamen erlaubt. `Bump` steht jetzt in `properNouns` in `commitlint.config.mjs`, der einen Quelle für commitlint und `tools/check_commits.py`. Nebenbefund dabei: ein Apostroph in einem Kommentar innerhalb der Liste würde den Parser des Python-Checks täuschen; der Kommentar steht deshalb über der Liste.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
