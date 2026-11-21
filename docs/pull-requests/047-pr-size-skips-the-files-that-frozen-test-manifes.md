# PR #47: fix(process): PR size skips the files that frozen-test manifests list

**Gemergt** · gemergt am 28. Oktober 2026 · **+32 / −5** Zeilen in 2 Dateien · Branch `fix/pr-size-frozen`

[← Alle Pull Requests](README.md) · [HTML-Fassung](047-pr-size-skips-the-files-that-frozen-test-manifes.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **System** (Größen-Gate in pr.yml) · Nutzen: **mittel**
> **Empfehlung:** gezielt `tools/check_pr_size.py`

## Für Marco

**Was und warum:** Das Größen-Gate hat bisher eingefrorenen Testcode des Testdesigners als Produktionscode gezählt, nämlich die Cucumber-Steps unter `features/steps/` und die Helfer unter `src/testing/`. Dadurch kam #45 (privates Repo) auf 932 statt 671 Zeilen und war gesperrt (Grenze 800). Ab jetzt zählt nicht mehr mit, was ein Manifest unter `.claude/frozen/*.json` auflistet. Das betrifft nur vom Testdesigner freigegebene Dateien, die der Implementierer nicht anfassen darf.

**Belegt:**
- Zwei neue Tests, beide zuerst rot (Commit [Code-Auszug entfernt]), dann grün.
- Alle Werkzeugtests OK.
- Echter Lauf gegen `task/25-2`: [Code-Auszug entfernt].

**Abweichung:** keine. Der Punkt stand als Nacharbeit in #44.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
