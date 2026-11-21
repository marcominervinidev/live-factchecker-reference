# PR #46: fix(ci): nightly mutation job takes the last green nightly of its own branch only

**Gemergt** · gemergt am 28. Oktober 2026 · **+4 / −1** Zeilen in 1 Dateien · Branch `fix/nightly-last-green`

[← Alle Pull Requests](README.md) · [HTML-Fassung](046-nightly-mutation-job-takes-the-last-green-nightl.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (nur der Mutationsjob im Nachtlauf) · Nutzen: **mittel** (ohne den Fix ist der Nachtlauf auf `main` rot)
> **Empfohlene Review-Tiefe:** überfliegen

## Für Marco

**Was und warum:** Der geplante Nachtlauf auf `main` ist heute früh rot geworden (Lauf (privates Repo)), mit [Code-Auszug entfernt].

Die Ursache waren meine Nachweis-Läufe von `nightly` auf dem Branch `task/25-1`. Der Mutationsjob sucht sich den letzten grünen Nachtlauf, egal auf welchem Branch. Gefunden hat er einen Commit von `task/25-1`. Diesen Commit hat `main` durch den Squash-Merge nie bekommen, deshalb „bad object“.

Der Fix besteht aus zwei Teilen:
- Es zählen nur noch grüne Nachtläufe **desselben Branches**.
- Ist der gefundene Commit unbekannt, testet der Job die Änderungen seit `HEAD~1`.

**Deine Entscheidung:**

- [ ] Workflow-Änderung im Mutationsjob, als Ergänzung zu deiner Ausnahme D4 (4 Zeilen).

*[Abschnitt entfernt: Code-Rundgang]*
