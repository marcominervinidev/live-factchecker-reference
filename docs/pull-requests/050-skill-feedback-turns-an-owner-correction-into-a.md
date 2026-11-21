# PR #50: feat(process): skill feedback turns an owner correction into a lesson and a proposed rule

**Gemergt** · gemergt am 28. Oktober 2026 · **+27 / −0** Zeilen in 1 Dateien · Branch `process/feedback-skill`

[← Alle Pull Requests](README.md) · [HTML-Fassung](050-skill-feedback-turns-an-owner-correction-into-a.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (ein neuer Skill) · Nutzen: **mittel**
> **Empfohlene Review-Tiefe:** überfliegen

## Für Marco

**Was und warum:** Neuer Skill `/feedback`, übernommen aus deinem Playwright-Repo. Du tippst [Code-Auszug entfernt]. Claude findet die Ursache und prüft, ob ein Werkzeug den Fehler schon fängt. Dann trägt es den Fehler über den bestehenden Skill `lesson` in `docs/lessons.md` ein und **schlägt** eine konkrete Regel vor: Text, Zieldatei und Zeile. **Geschrieben wird erst nach deinem „ja“**, als kleiner PR.

| Aus dem Playwright-Repo | Angepasst an v2 |
|---|---|
| Ursachen-Kategorien | auf v2 zugeschnitten: Testdesign, Code, Prozess, Agentenverhalten, Werkzeug |
| Regel-Checkliste (spezifisch, NEVER/ALWAYS/PREFER/AVOID, richtiger Ort, keine Dopplung) | übernommen |
| Zieldateien | Reihenfolge aus `lesson`: zuerst eine automatische Prüfung, dann Hook, dann `.claude/rules`, dann Rolle, dann Skill, `CLAUDE.md` zuletzt |
| Claude schreibt die Regel sofort | **nur nach deinem Ja**. Du darfst schon beim ersten Auftreten befördern; der Standard „erst ab dem zweiten Mal“ aus `lesson` bleibt sonst bestehen. |

**Deine Entscheidung:**

- [ ] Neuer Skill, Prozessänderung.

*[Abschnitt entfernt: Code-Rundgang]*
