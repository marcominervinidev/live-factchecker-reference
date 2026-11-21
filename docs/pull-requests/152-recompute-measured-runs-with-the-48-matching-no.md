# PR #152: chore(evals): recompute measured runs with the #48 matching, no API cost (#48 task 7)

**Gemergt** · gemergt am 4. November 2026 · **+6115 / −11** Zeilen in 15 Dateien · Branch `task/48-7`

[← Alle Pull Requests](README.md) · [HTML-Fassung](152-recompute-measured-runs-with-the-48-matching-no.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (neues Skript, neue Berichte neben den alten, README) · Nutzen: **hoch** (die gemessenen Läufe zeigen die Zahlen mit dem richtigen Matching)
> **Empfohlene Review-Tiefe:** Tabelle unten lesen, Rest überfliegen

**Ticket:** #48 („Evals-Harness: Latenz bei Retries, Korpus-Hash, Matching und weitere Befunde aus dem Code-Review“), Task 7 „Nachrechnen gemessener Läufe“

## Für Marco: Review-Leitfaden

**Was und warum:** Deine Entscheidung zu Frage 10: „nach dem Fix ein einmaliges Skript über die gespeicherten Richterurteile, ohne API-Kosten“, den Vergleichsbericht neu erzeugen. `evals/tools/nachrechnen_48.py` beantwortet jede Richterfrage nur aus den im Lauf gespeicherten Urteilen; die Netzwerkverbindung ist im Prozess gesperrt. Neue Berichte `*-nachgerechnet-48.md` liegen neben den unveränderten Originalen. Kein Urteil fehlte, die Zahlen sind vollständig.

| Lauf | Kennzahl | vorher → nachher |
|---|---|---|
| Probe 6 | Recall, Treffer, Dubletten | unverändert |
| Replay `audio-2026-10-27` | Recall hoch | 0,624 → 0,630 |
| | Recall hoch nach ADR 0009 | 0,418 → 0,424 |
| | Latenz p95 Treffer | 16,97 → 18,39 s |
| `audio-2026-10-26` | Recall, Treffer | unverändert; Latenz p95 Treffer 21,85 → 21,73 s |
| Live `audio-live-2026-10-28` (Latenz-Gate) | Recall, Treffer | unverändert |
| | Latenz p95 Treffer | 16,33 → 17,91 s (Schwelle 20 s) |
| | Zuschreibung | 0,824 → 0,882 |

Die Latenz p95 der Treffer steigt, weil nach deiner Regel zu Frage 1 („zeitliche Nähe nur als zweites Kriterium“) bei Gleichstand manchmal eine spätere Karte der Treffer ist.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine

**Abweichungen vom Ticket:** keine

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
