# PR #147: fix(evals): rejudge carries the speaker mapper costs (#48 task 5)

**Gemergt** · gemergt am 3. November 2026 · **+291 / −2** Zeilen in 3 Dateien · Branch `task/48-5`

[← Alle Pull Requests](README.md) · [HTML-Fassung](147-rejudge-carries-the-speaker-mapper-costs-48-task.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (nur `evals/src/harness/rejudge.py`, 6 Zeilen) · Nutzen: **mittel** (Kosten je Minute nach einem Rejudge wieder stimmig)
> **Empfohlene Review-Tiefe:** überfliegen

**Ticket:** #48 („Evals-Harness: Latenz bei Retries, Korpus-Hash, Matching und weitere Befunde aus dem Code-Review“), Task 5 „Rejudge-Kosten“

## Für Marco: Review-Leitfaden

**Was und warum:** Befund 5 sagt: „In [Code-Auszug entfernt] fehlen `kosten_usd_speaker_mapper` und `kosten_usd_pro_min_ohne_speaker_mapper`. […] Die Summe dagegen stammt aus dem Ursprungslauf.“ Nach einem Rejudge passten Kosten je Minute und ihre Teile nicht mehr zusammen. Deine Entscheidung zu Frage 6: „die Mapper-Kosten übernehmen wie die übrigen [Code-Auszug entfernt]“. Genau das macht der PR.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine

**Abweichungen vom Ticket:** keine

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
