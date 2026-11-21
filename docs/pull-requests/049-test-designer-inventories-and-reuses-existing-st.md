# PR #49: docs(process): test designer inventories and reuses existing steps, critic checks step reuse

**Gemergt** · gemergt am 28. Oktober 2026 · **+19 / −7** Zeilen in 3 Dateien · Branch `docs/step-reuse`

[← Alle Pull Requests](README.md) · [HTML-Fassung](049-test-designer-inventories-and-reuses-existing-st.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **niedrig** · **revertibel** · Wirkradius: **örtlich** (Rollen Testdesigner und Kritiker, Testregeln) · Nutzen: **mittel**
> **Empfohlene Review-Tiefe:** überfliegen

## Für Marco

**Was und warum:** Aus deinem Playwright-BDD-Repo übernehme ich die Regeln zur Wiederverwendung von Steps. Der Testdesigner listet ab jetzt zuerst alle vorhandenen Steps auf, nimmt deren Wortlaut und schreibt neue Steps nur für echte Lücken. Der Kritiker prüft das. Außerdem behebt der PR einen Widerspruch: Die Rolle kannte die 2a-Steps unter `services/<name>/features/steps/` noch nicht (deine Entscheidung vom 27.10.).

| Übernommen | Wohin |
|---|---|
| Zuerst Bestand aufnehmen, exakter Wortlaut, Parameter statt Varianten, neue Steps nur bei echten Lücken | `test-designer.md` „Step reuse“, `tests.md` |
| Liste „New steps“ mit Begründung, Liste „Redundancy“ mit Fundstelle und Vorschlag zum Zusammenführen | Bericht des Testdesigners |
| Checkliste: jeder Step genau eine Definition, Wortlaut gleich, keine verwaisten Steps, keine Duplikate oder Beinahe-Duplikate, einheitlicher Stil, kein modulweiter Zustand | `critic.md` Punkt 7 |
| Dünne Steps, Zustand in der Cucumber-World, kein `try/catch`, das Fehler verschluckt; Kopfkommentar mit Feature und Issue | `test-designer.md` |

| Bewusst nicht übernommen | Warum |
|---|---|
| `createBdd()` aus playwright-bdd, MCP zur Prüfung von Selektoren, Page Objects mit `WeakMap` | Das gehört zur Stufe 4 mit Browser und kommt erst mit Inkrement 2. Dann übernehme ich es im Gerüstticket. |
| „Error Learning Policy“: Agenten schreiben nach Fehlern selbst neue Regeln in `CLAUDE.md` oder in Agentendateien | In diesem Repo ändert nur der Owner die Regeln, über Retro und Synthese-Notizen. Agenten, die sich ihre Regeln selbst schreiben, widersprechen dem Selbstschutz. |
| Healer: Features nie ändern | Das ist hier schon strenger gelöst: Eingefrorene Dateien sind per Hash geschützt. |

**Deine Entscheidung:**

- [x] Die Rollen Testdesigner und Kritiker ändern sich (Prozessregel).

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
