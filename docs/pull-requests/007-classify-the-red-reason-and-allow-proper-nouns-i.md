# PR #7: fix(ci): classify the red reason and allow proper nouns in commit subjects

**Gemergt** · gemergt am 25. Oktober 2026 · **+536 / −47** Zeilen in 16 Dateien · Branch `process/check-fixes`

[← Alle Pull Requests](README.md) · [HTML-Fassung](007-classify-the-red-reason-and-allow-proper-nouns-i.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (Prüfskripte und Tests, kein Produktcode) · Wirkradius: **örtlich** (CI und Pre-Commit) · Nutzen: **hoch** (ohne den Fix blockiert jedes Ticket mit neuem Modul in CI)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #121 (privates Repo) · **Task:** 1 von 1 · **Urteile:** kein Abnahmelauf (Werkzeuge; Stufe 0 und Unit-Tests der Tools)

## Für Marco: Review-Leitfaden

**Was und warum:** Zwei Prüfskripte widersprachen den eigenen Regeln. Rot-vor-Grün wertete "Cannot find module" pauschal als falschen Rot-Grund, obwohl ein fehlendes Modul laut Testdesigner-Rolle der richtige Grund ist; der Commit-Check sperrte Eigennamen wie "Sonar" als erstes Wort. Dazu fehlten Tests für drei Werkzeuge, und die Limit-Wächter-Tests liefen nirgends.

```text
tools/classify_red_reason.py   neu: liest das Vitest-Log, entscheidet richtig/falsch
  fehlendes relatives Modul oder @lfc/-Alias, nicht im Baum  -> richtig (Exit 0)
  fehlendes Paket, SyntaxError, Ladefehler, leeres Log        -> falsch (Exit 1)
tools/check_red_before_green.sh ruft den Helfer statt grep
commitlint.config.mjs           exportiert properNouns (48 Namen); check_commits.py liest sie
tools/tests/                    +22 Tests (59 statt 37): red reason, proper nouns, model sync, nightly trend
ci.yml, lefthook.yml            Limit-Wächter-Tests (22) laufen mit
```

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] Inline-commitlint-Plugin behalten oder auf `subject-case` zurück.

**Abweichungen vom Ticket:** `.claude/agents/critic.md` Zeile 25 ("not a syntax or import error") nicht angefasst (nicht im Umfang). Der erste Commit (rote Tests) ist für sich genommen rot, wie vorgesehen; ab dem zweiten Commit ist alles grün.

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
