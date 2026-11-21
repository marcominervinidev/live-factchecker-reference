# PR #142: ci(ci): dependabot leaves the majors of typescript and @types/node to their own PR

**Gemergt** · gemergt am 3. November 2026 · **+7 / −0** Zeilen in 1 Dateien · Branch `ci/dependabot-majors`

[← Alle Pull Requests](README.md) · [HTML-Fassung](142-dependabot-leaves-the-majors-of-typescript-and-t.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** (eine Konfigurationsdatei) · Wirkradius: **örtlich** · Nutzen: **mittel** (der gruppierte npm-PR wird wieder mergebar)
> **Empfohlene Review-Tiefe:** überfliegen

**Ticket:** keins, Folge aus dem Dependabot-PR #132 (privates Repo) („Bump the npm group across 1 directory with 10 updates“), dessen Stufe 0 rot ist: [Code-Auszug entfernt]

## Für Marco: Review-Leitfaden

**Was und warum:** Der gruppierte npm-PR hebt zwei Pakete um eine Hauptversion: `typescript` 6.0 auf 7.0 (das kann typescript-eslint noch nicht, deshalb ist Stufe 0 rot) und `@types/node` 24 auf 26 (die Typen sollen zur Laufzeit Node 24 aus `.nvmrc` passen). Dependabot lässt diese beiden Hauptversionen jetzt aus der Gruppe heraus; kleinere Updates kommen weiter.

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] #132 schließen, sobald dieser PR gemergt ist; Dependabot legt die Gruppe dann ohne die beiden Hauptversionen neu an. Empfehlung: ja.

**Abweichungen vom Ticket:** keine

*[Abschnitt entfernt: Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
