# PR #67: feat(evals): audio mode with speaker mapper and ADR 0009 counterfactual (plan #73)

**Gemergt** · gemergt am 1. November 2026 · **+20152 / −262** Zeilen in 74 Dateien · Branch `evals/audiomodus-v2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](067-audio-mode-with-speaker-mapper-and-adr-0009-coun.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (nur `evals/`, kein Produktcode, kein Vertrag) · Wirkradius: **örtlich** (Mess-Harness) · Nutzen: **hoch** (STT-Verlust gemessen, Grundlage für #124 (privates Repo) und #125 (privates Repo))
> **Empfohlene Review-Tiefe:** überfliegen

**Ticket:** #128 (privates Repo) (geschlossen) · Folgetickets #124 (privates Repo), #125 (privates Repo) · **Visuelle Review-Anleitung:** `docs/schaubilder/073-audiomodus-stt-verlust.html` (#52), [privates Artifact, nicht veröffentlicht]

## Für Marco: Review-Leitfaden

**Was und warum:** Der Harness bekommt den Audiomodus und die Messung dazu. Ein Deepgram-Mitschnitt wird mit simulierter Uhr abgespielt. Der Speaker Mapper ordnet Namen zu (ADR 0008). ADR 0009 läuft als Halten oder als Gegenrechnung. Ergebnis: STT-Verlust Recall −0,09, Latenz live 16,3 s, Zuschreibung 0,68.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Größe über der Sperrgrenze (1350 Produktionszeilen, Grenze 800) als Ausnahme für den Mess-Harness akzeptieren.
- [ ] Prüfung „Eval-Bericht“: Die Messung lief auf den Commits des Branches `evals/audiomodus` (bis fa3750f) und nicht auf diesem Squash-Commit.

**Abweichungen vom Ticket:** keine. Ersetzt den Branch `evals/audiomodus` (gleicher Inhalt, auf aktuellem main zusammengefasst).

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
