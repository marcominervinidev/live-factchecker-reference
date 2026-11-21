# PR #5: build(deps): dependabot, digest pins and attestations for the pipeline

**Gemergt** · gemergt am 25. Oktober 2026 · **+44 / −4** Zeilen in 6 Dateien · Branch `process/dependabot`

[← Alle Pull Requests](README.md) · [HTML-Fassung](005-dependabot-digest-pins-and-attestations-for-the.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (nur CI-Konfiguration und Doku) · Wirkradius: **örtlich** (CI) · Nutzen: **mittel** (Lieferkette, Aktualisierung der Pins)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #126 (privates Repo) · **Task:** 1 von 1 · **Urteile:** kein Abnahmelauf (reine CI-Konfiguration ohne Produktcode)

## Für Marco: Review-Leitfaden

**Was und warum:** v2 pinnt Actions per Commit-SHA, aber nichts hielt die Pins aktuell, Dependabot Alerts waren aus, Images gingen ohne Provenance und SBOM nach GHCR, und drei Werkzeug-Images liefen per Tag. Dieser PR bringt `dependabot.yml` (Actions und Workflow-Images wöchentlich, gruppiert, Prefix [Code-Auszug entfernt]), Attestations am Publish-Schritt und Digest-Pins für hadolint, semgrep und trivy.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Dependabot Alerts und Security Updates in den Repo-Einstellungen einschalten (nur du kannst das).

**Abweichungen vom Ticket:** "Trivy liest das SBOM nachts" nicht umgesetzt (nightly scannt weiter das Image direkt); Cosign erst mit dem Betriebsmodell (plan #56 (privates Repo)).

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
