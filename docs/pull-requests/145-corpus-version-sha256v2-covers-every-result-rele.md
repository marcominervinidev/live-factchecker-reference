# PR #145: fix(evals): corpus version sha256v2 covers every result-relevant input (#48 task 2)

**Gemergt** · gemergt am 3. November 2026 · **+173 / −6** Zeilen in 3 Dateien · Branch `task/48-2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](145-corpus-version-sha256v2-covers-every-result-rele.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **Messwerte** (alte Läufe lassen sich nur noch mit [Code-Auszug entfernt] rejudgen) · Nutzen: **hoch** (Checkpoints und Rejudge erkennen jede ergebnisrelevante Änderung am Golden Set)
> **Empfohlene Review-Tiefe:** mittel

**Ticket:** #48, Task 2 „Korpusversion“

## Für Marco: Review-Leitfaden

**Was und warum:** Befund 2: „`corpus_version()` hasht nur Slug, Transkript und Labels. Nicht enthalten sind Setting, Sprecher-Aliasse, öffentliche und private Personen, Teil und Dauer. Folge: `config_hash()` übernimmt nach solchen Änderungen alte Checkpoints.“ Jetzt nach deiner Frage 5: Präfix `sha256v2:`; im Hash das ganze `setting.json`, Teil, Sprache und Personen (mit öffentlich/privat) aus `source.md`, Teil und Dauer aus `index.json`.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine

**Abweichungen vom Ticket:** keine. Zwei Folgen, die du kennen solltest:
- `merge` lehnt jetzt jeden Lauf von vor #48 neben einem neuen ab, mit der Meldung „verschiedene Golden Sets“. Frage 5 nannte nur Rejudge und [Code-Auszug entfernt].
- Ein Rejudge eines alten Laufs sagt „Die Labels haben sich seit dem Lauf geändert“, obwohl nur die Hash-Version wechselte. Eine eigene Meldung kommt mit Task 7.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
