# PR #146: fix(evals): maximum bipartite matching per counting rule (#48 task 3)

**Gemergt** · gemergt am 3. November 2026 · **+214 / −19** Zeilen in 5 Dateien · Branch `task/48-3`

[← Alle Pull Requests](README.md) · [HTML-Fassung](146-maximum-bipartite-matching-per-counting-rule-48.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **Messwerte** (Recall und Dubletten neu gerechneter Läufe ändern sich) · Nutzen: **hoch** (kein verpasstes Label mehr, nur weil eine Karte zuerst kam)
> **Empfohlene Review-Tiefe:** mittel, Spec-Satz lesen

**Ticket:** #48, Task 3 „Matching“

## Für Marco: Review-Leitfaden

**Was und warum:** Befund 3: „Karte 1 passt zu A und B, Karte 2 nur zu A. Ergebnis: B gilt als verpasst, obwohl zwei Treffer möglich sind.“ Deine Entscheidung zu Frage 1: „maximales bipartites Matching je Zählregel; zeitliche Nähe nur als zweites Kriterium“, Messaufbau 4.3 im selben PR nachgezogen. Im Replay 2026-10-27, Wdh. 1, macht das 103 → 104 von 165 Labels.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine. Die zweite Stufe für schon vergebene Labels bleibt wie entschieden in #144 („eigenes Folgeticket, denn es kostet Richteraufrufe“).

**Abweichungen vom Ticket:** keine. Alte Läufe ändern ihre Zahlen erst beim Nachrechnen in Task 7 (Frage 10: „nach dem Fix ein einmaliges Skript über die gespeicherten Richterurteile, ohne API-Kosten“).

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
