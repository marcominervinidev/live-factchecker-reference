# PR #38: fix(process): stop-tests checks frozen files by content, not by the diff to main

**Gemergt** · gemergt am 27. Oktober 2026 · **+41 / −14** Zeilen in 4 Dateien · Branch `process/frozen-by-content`

[← Alle Pull Requests](README.md) · [HTML-Fassung](038-stop-tests-checks-frozen-files-by-content-not-by.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (ein Hook, kein Produktcode) · Wirkradius: **System** (Stop-Hook jeder Agenten-Sitzung) · Nutzen: **hoch** (ohne ihn bleibt jeder Implementierer hängen)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #25 · **Task:** Voraussetzung für Task 1 · **Urteile:** keine

## Für Marco: Review-Leitfaden

**Was und warum:** Der Stop-Hook hat jede eingefrorene Datei als Verstoß gezählt, sobald sie im Unterschied zu `main` steht. Auf einem Task-Branch stehen die roten Tests aber absichtlich dort. Jetzt vergleicht der Hook den Inhalt mit der Prüfsumme im Manifest: unverändert → durch, verändert → blockiert. Von dir erlaubt am 2026-10-27.

```text
vorher: Datei im Diff zu origin/main und eingefroren → blockieren
jetzt:  Manifest hat sha256 → blockieren, wenn Inhalt ≠ freigegebene Prüfsumme
        Manifest ohne sha256 → wie vorher
```

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine neuen.

**Abweichungen vom Ticket:** keine

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
