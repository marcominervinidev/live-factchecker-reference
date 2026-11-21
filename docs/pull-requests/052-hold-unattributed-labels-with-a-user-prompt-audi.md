# PR #52: docs(docs): hold unattributed labels with a user prompt, audio mode thresholds unchanged (plan #73)

**Gemergt** · gemergt am 28. Oktober 2026 · **+217 / −11** Zeilen in 9 Dateien · Branch `docs/adr0009-zurueckhalten-v2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](052-hold-unattributed-labels-with-a-user-prompt-audi.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> Ersetzt #59 (privates Repo) (gleicher Inhalt auf aktuellem main, ein Commit mit gültigem Scope; Konflikt mit dem Nachtrag „Protokoll ohne Text“ in ADR 0009: beide Nachträge behalten).

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (nur Doku, aber Datenschutzregel und Sprecherregel) · Wirkradius: **dienstübergreifend** (Erkennung, Speaker Mapper, Datenschutzmodell, Clients, Messaufbau) · Nutzen: **hoch** (32 von 53 verlorenen Talkshow-Treffern im Audiomodus; mit Rückfrage ein Weg, die 33 Labels zurückzuholen, die ADR 0009 kosten würde)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #128 (privates Repo) · Übersicht: [privates Artifact, nicht veröffentlicht] (Kopie: `docs/schaubilder/073-audiomodus-stt-verlust.html`) · Folgeticket Zuschreibung: #65 (privates Repo)

## Für Marco: Review-Leitfaden

**Was und warum:** Vier Nachträge nach dem Audiomodus, wie von dir am 2026-10-27 und 2026-10-28 entschieden.

- ADR 0009, Nachtrag 2026-10-27: Segmente eines Labels ohne Attribution werden im Modus Sendung bis zu 30 s zurückgehalten statt sofort verworfen.
- ADR 0008, Nachtrag 2026-10-27: Die Reihenfolge des Sprechens ("Moderation spricht zuerst") ist keine Quelle mehr; sie hat in vier von sechs Talkshows den falschen Namen gesetzt.
- **ADR 0009, Nachtrag 2026-10-28 (G1):** Über das Mikrofon fragt die App während des Zurückhaltens am Label "Sprecher B: wer ist das?" (Namen aus dem Setting, dazu "Niemand aus der Sendung / ausnehmen"). Ein Name ist eine Nutzerzuordnung (`certain`, ADR 0008) und gibt die Segmente in der Frist frei; "ausnehmen" verwirft sofort; ohne Antwort wird verworfen wie bisher. Kanalabgriff unberührt. Grund: Mit ADR 0009 fiele der Recall (nur hoch) von 0,624 auf 0,418 (Talkshow 0,39), 33 Labels gingen verloren, Latenz p95 23,1 s statt 16,3 s; der Mapper allein schafft Zuschreibung 0,677, in Probe 6 nannte [Golden-Set-Ausschnitt] in fünf Minuten keinen Namen.
- **ADR 0003, Nachtrag 2026-10-28 (G4):** Audiomodus gemessen, Schwellen unverändert. Die Wiedervorlage der Latenz greift nicht (live 16,3 s, Gate 20 s); 23,1 s mit ADR 0009 ist ein Preis der Datenschutzregel. Zuschreibung verfehlt (#65), Talkshow verfehlt schon im Text, STT-Verlust Recall 0,09.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Frist 30 s als Startwert passt (wird im Audiomodus gemessen)
- [ ] Hinweis an #61 (privates Repo) (Anwaltsfrage 1) nötig, jetzt mit Rückfrage?
- [ ] "Ausnehmen" in der Rückfrage gleich "Sprecher ausnehmen" ([Code-Auszug entfernt] für den Rest der Session)?
- [ ] Rückfrage auch beim Eingabegerät (Line-In, USB vom TV), nicht nur beim Mikrofon?

**Abweichungen vom Ticket:** Das Schaubild heißt `073-…` statt `050-…`, weil die Nummern der vorhandenen Dateien die Ticketnummer sind (010 = #78 (privates Repo), 049 = #110 (privates Repo)). Die übrigen Schaubilder unter `docs/schaubilder/` bleiben als Stand ihrer Entscheidung unverändert.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
