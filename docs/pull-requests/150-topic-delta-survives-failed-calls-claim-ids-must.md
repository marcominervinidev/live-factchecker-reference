# PR #150: fix(evals): topic delta survives failed calls, claim ids must hold the wording (#48 task 4)

**Gemergt** · gemergt am 3. November 2026 · **+365 / −13** Zeilen in 5 Dateien · Branch `task/48-4`

[← Alle Pull Requests](README.md) · [HTML-Fassung](150-topic-delta-survives-failed-calls-claim-ids-must.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **Messwerte** (echte Läufe verwerfen mehr Behauptungen als Probe 6, `audio-2026-10-27` und der Replay) · Nutzen: **hoch** (keine Karte mit falschen Zeiten, keine verlorenen Segmente beim Topic)
> **Empfohlene Review-Tiefe:** mittel; eine Entscheidung

**Ticket:** #48, Task 4 „Topic-Delta und Claim-Vertrag“. Gestapelt auf #149 (Task 1), weil beide `pipeline.py` ändern; Basis dieses PR ist `task/48-1`. Erst #149 mergen, dann zeigt dieser PR nur noch seine eigenen Commits.

## Für Marco: Review-Leitfaden

**Was und warum:**
- Befund 4: „`call_topic_extractor()` setzt `topic_last_t` schon vor dem Ergebnis. `process_topics()` setzt bei einem Fehler nicht zurück.“ Jetzt merkt sich der Harness, welche Segmente eine erfolgreiche Antwort bekommen haben; scheitert ein Aufruf, gehen seine Segmente in den nächsten.
- Robustheit: „Ein Wortlaut aus Segment X mit der ID von Segment Y kommt durch, und `make_card()` übernimmt dann falsche Zeiten.“ Jetzt verworfen und gezählt (Frage 9: „verwerfen und zählen, wie Auslegung 32 je Element“), auch bei überzähliger Id (Frage 13: „jede genannte Id muss Wörter des Wortlauts enthalten“).

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] Die Prüfung ist etwas strenger als der Wortlaut von Frage 13: Ein Vorkommen des Wortlauts muss **genau** die genannten Segmente abdecken. Empfehlung: so bestätigen.

**Abweichungen vom Ticket:** die strengere Auslegung oben. Zählung: ein Wortlaut aus Segment X mit der Id von Y zählt jetzt als Grund `segment_ids`, nicht `wortlaut`.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
