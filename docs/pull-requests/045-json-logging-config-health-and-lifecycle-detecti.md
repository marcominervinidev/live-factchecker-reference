# PR #45: feat(service-kit): JSON logging, config, health and lifecycle; detection service (T1 task 2)

**Gemergt** · gemergt am 28. Oktober 2026 · **+3570 / −55** Zeilen in 41 Dateien · Branch `task/25-2`

[← Alle Pull Requests](README.md) · [HTML-Fassung](045-json-logging-config-health-and-lifecycle-detecti.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (Logformat und Health-Endpunkte sind die Vorlage für jeden späteren Dienst, dazu `ci.yml` Stufe 2a) · Wirkradius: **System** · Nutzen: **hoch** (erster Dienst, Referenz-Workspace)
> **Empfohlene Review-Tiefe:** Zeile für Zeile bei `logger.ts`, `lifecycle.ts` und dem Make-Ziel `test-integration`; sonst gezielt

**Ticket:** #25 · **Task:** 2 von 3 · **Urteile:** kein Abnahmelauf in Task 2 (der Runner kommt mit Task 3)

## Für Marco: Review-Leitfaden

**Was und warum:** Es gibt jetzt das Service-Kit `@lfc/service-kit`, das jeder Dienst nutzt:
- JSON-Logger mit geschlossenem Feldsatz;
- Konfiguration nur aus der Umgebung, Secrets als [Code-Auszug entfernt];
- `/health` und `/ready`;
- geordnetes Herunterfahren bei SIGTERM.

Der erste Dienst `@lfc/detection` verdrahtet nur das Kit mit Redis und ruft noch kein Modell auf. Stufe 2a (Readiness gegen echtes Redis) läuft lokal und in CI auf demselben Weg: [Code-Auszug entfernt].

*[Code-Auszug entfernt]*

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] Größe: **691 eigene Produktionszeilen** (Ticket: etwa 300; Warnung ab 400, Sperre ab 800).
- [x] `.semgrepignore` für drei eingefrorene Testdateien mit Test-Dummies (`pw-25-…`).
- [x] #43 und #47 sind gemergt, der Branch ist auf `main` aktualisiert.

**Abweichungen vom Ticket** (neues Verhalten, das jeder spätere Dienst erbt; Herkunft in Klammern):
- `ci.yml`: Stufe 2a läuft über [Code-Auszug entfernt], `WS` kommt aus der Umgebung.
- [Sicherheitsdetail entfernt]
- ESLint-Override nur für fünf eingefrorene Dateien (E1). **Neue Lint-Regeln** für Produktionscode: `no-console` sowie `no-restricted-properties` für `process.stdout` und `process.stderr` außerhalb von `logger.ts`.
- **Start verweigert**, wenn [Code-Auszug entfernt] gesetzt ist; sonst würde ioredis das Redis-Passwort ausgeben.
- **`event` und `sessionId` höchstens 64 Zeichen**. Muster und Liste der Event-Namen folgen mit T1b.
- **Secret-Datei** nur als reguläre Datei bis 4 KiB.
- **[Code-Auszug entfernt]:** keine Query, kein Fragment, nur `/<db>` als Pfad, Port 1–65535. ioredis bekommt Host, Port, DB und TLS einzeln.
- [Sicherheitsdetail entfernt]
- `/ready` antwortet nach SIGTERM nie mehr 200, auch wenn der Check schon vorher lief (Reviewer M3).
- `procps` in der Toolbox, weil Stryker `ps` braucht.
- [Sicherheitsdetail entfernt]

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| @ac-1, @ac-2 | 1 | `packages/service-kit/src/logger.test.ts` (14) | ✓ `4429c0e`: „Cannot find module ./logger.ts“ |
| @ac-5, @ac-6 (Teil) | 1 | `packages/service-kit/src/health.test.ts` (5) | ✓ „./health.ts“ |
| @ac-3, @ac-4 | 1 | `services/detection/src/config.test.ts` (17) | ✓ „./config.ts“ |
| @ac-4, @ac-5, @ac-7 (Teil) | 1 | `services/detection/src/main.test.ts` (4) | ✓ „./main.ts“ |
| @ac-6, @ac-7 | 2a | `services/detection/features/readiness.feature` (3 Szenarien, 21 Steps) | ✓ am Grundgerüst `c804f76`: „Cannot find module …/src/main.ts“ |

Zusätzlich hat der Implementierer **eigene Tests** für Verhalten geschrieben, das ihm gehört (`tests.md` erlaubt das). Die Zeitwerte stehen dort als Literale aus den Entscheidungen, nicht aus Konstanten im Code:

| Thema | Datei |
|---|---|
| 2-s-Check-Timeout (Entscheidung 3), `/ready`-Race nach SIGTERM | `packages/service-kit/src/health.ready.test.ts` |
| 5-s-Drain, Stopp-Frist (Exit ≤ 10 s, AC7), `service.port_unavailable` | `packages/service-kit/src/lifecycle.test.ts` |
| 64-Zeichen-Grenze | `packages/service-kit/src/logger.limits.test.ts` |
| DEBUG-Verbot, leere, zu große oder nicht reguläre Secret-Datei | `packages/service-kit/src/config.test.ts` |
| [Code-Auszug entfernt]: Query, Fragment, Pfad, Port 0 | `services/detection/src/config.redis.test.ts` |

</details>

*[Abschnitt entfernt: Code-Rundgang]*

<details><summary><b>Agent-Bilanz</b></summary>

| Rolle | Modell | Aufrufe | Loops bis grün |
|---|---|---|---|
| implementer | Opus 5.5 (high) | 4 Runden | 2, 1, 1, 1 |
| reviewer | Opus 5.5 (xhigh) | 4 | Runde 4: Code **freigeben** |
| security-reviewer | Opus 5.5 (xhigh) | 2 | Runde 3: **freigeben** |
| architecture-reviewer | Fable 5.1 | 1 | **freigeben** |

</details>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
