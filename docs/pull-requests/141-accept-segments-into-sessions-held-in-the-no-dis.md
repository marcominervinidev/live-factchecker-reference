# PR #141: feat(detection): accept Segments into Sessions held in the no-disk Redis for 15 minutes

**Gemergt** · gemergt am 3. November 2026 · **+2947 / −51** Zeilen in 37 Dateien · Branch `task/27-3`

[← Alle Pull Requests](README.md) · [HTML-Fassung](141-accept-segments-into-sessions-held-in-the-no-dis.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (Security-Anteile nach der Herleitung der PR-Vorlage, `.github/pull_request_template.md`: „nicht revertibel = Verträge/Schema, Migration oder Datenverlust, Secrets/Security, CI/Branch-Schutz, nach außen sichtbares Verhalten“ und „hoch = nicht revertibel oder Wirkradius System“: die Server-Grenzen in `packages/service-kit/src/lifecycle.ts` gelten für jeden Dienst, Transkripttext liegt im Redis und der Nachtrag zu `docs/spec/datenschutz.md` ändert die Aufbewahrung, dazu die Scanner-Ausnahmen aus Entscheidung 5 unten („Scanner-Ausnahmen bestätigen“); Kette: #28 (privates Repo) („T3: Turn building and Tick plan“) Task 1 („Turn building“) und 2 („Tick plan and skip rule“) bauen auf dem Export `Logger` und der Logfeldliste auf, ein Revert nach deren Merge scheitert am Typecheck. Die Routes selbst sind intern und von der Edge nicht geroutet, Session-Daten verfallen nach 15 Minuten. Einstufung am 2026-10-30 vom Gesamtreview angehoben (Reviewer B1: „Merge-Gefahr in drei Entwürfen zu niedrig eingestuft“), vorher mittel/revertibel) · Wirkradius: **dienstübergreifend** (die Server-Grenzen und die `routes`-Option in `packages/service-kit` gelten für jeden Node-Dienst; das Logfeld `segmentId` ändert die geschlossene Feldliste) · Nutzen: **hoch** (Segment-Naht von Inkrement 1: T3 (#28 (privates Repo), „Turn building and Tick plan“) und T8 (`docs/process/tickets.md`, Zeile „T8 Measurement path“: „text-mode replay over the Golden Set through the segment seam“) bauen auf der Session auf)
> **Empfohlene Review-Tiefe:** `store.ts` (Lua) und `routes.ts` Zeile für Zeile, sonst gezielt die genannten Stellen

**Ticket:** #27 (privates Repo) („T2: Segment seam and Session: segment contract, Session in no-disk Redis, replay Inputs“) · **Task:** 3 von 3 („Session store and Segment routes in the detection service“) · **Urteile:** 2 von 2 passt, Kanarienvogel erkannt (blinder Richter auf Fable 5.1, lokaler Lauf `lfc-27-acc` vom 2026-10-30 auf `0685fa0d`; Urteile als Kommentar beim Öffnen, Quelle `evidence-27-3/judge.md`; auf `main` wird der Lauf wiederholt)

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum:** Der Dienst nimmt Segmente in Sessions an, die nur im Arbeitsspeicher liegen und nach 15 Minuten verfallen; Größe und Anzahl der Sessions sind begrenzt.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. 544 Produktionszeilen (Warnung ab 400, Sperre ab 800): ein PR oder `service-kit` abtrennen?** Empfehlung: ein PR.
- [x] [Sicherheitsdetail entfernt]
- [x] **3. Byte-Budget und [Code-Auszug entfernt] ohne Test der Lua-Logik?**
- [x] **4. Wörter und Sprecher-Labels im Session-Stream bestätigen?** Empfehlung: bestätigen; T3 ([#28](https://github.
- [x] **5. Scanner-Ausnahmen bestätigen (Rebase-Probe 2026-10-30, `30f08477`, `1f56b723`, `7d7b3b3f`)?** Empfehlung: alle bestätigen.

*[Abschnitt entfernt: Code-Rundgang]*

**Abweichungen vom Ticket:**

- Byte-Budget je Session und eine Obergrenze für gleichzeitige Sessions standen nicht im ursprünglichen Ticket; sie kommen aus deiner Entscheidung vom 2026-10-29 und stehen seitdem als AC19 im Ticket.
- Pfade über die Liste von Task 3 hinaus: `packages/service-kit` (`routes`, Server-Grenzen, `segmentId`, Export `Logger`), `.claude/rules/platform.md` (beide in `taskNotes.3` vorgesehen: „Production paths Task 3 needs beyond the ticket's list; kept out of `tasks` on purpose, because every path there is frozen for the implementer.“), `.claude/rules/pipeline.md`, `docs/spec/datenschutz.md` (datierter Nachtrag), `compose.yml`, `.semgrepignore` (Entscheidung 5 c: Scanner-Ausnahme für die eingefrorene `config.session.test.ts`) und nach dem Rebase `compose.dev.yml` (Gesamtreview W3: „[Code-Auszug entfernt] hängt `@lfc/contracts` nicht ein“, W12).
- Die Lebensdauer ist keine Konstante, wie im Ticket unter Shape steht („every write sets the lifetime (900 s, constant; the store takes the lifetime as a constructor argument so 2a can use seconds) on all keys of the Session“), sondern kommt aus [Code-Auszug entfernt] (Tor 1 (privates Repo): „[Code-Auszug entfernt] aus der Umgebung, ganze Sekunden ab 1.“).
- Drei Entsperrungen eingefrorener Dateien durch dich (Manifest `unlocks`). Beleg für den 2a-Lauf nach dem dritten Nachtrag: 27 Szenarien, 230 Schritte bestanden (lokal, `evidence-27-3/2a-addendum3b.log`); drei Spezifikations-Mutanten (Index nie aufgeräumt, Index beim Anhängen nicht verlängert, Budget nach UTF-16-Länge) fallen je am gemeinten Szenario (`2a-addendum3b-mutant-*.log`).
- [Sicherheitsdetail entfernt]
- [Kontodetail entfernt] Die Rotläufe sind auf der Ersatzbasis `task/27-1` aufgenommen und werden auf `main` neu aufgenommen (Rebase-Probe: 23 von 27 rot, siehe „Belegt durch“).
- Agenten haben die `gh`-CLI nur lesend benutzt, obwohl `implementer.md` sie verbietet (Abschnitt „Forbidden, no exceptions“: „[Code-Auszug entfernt], `gh`, branch switching, `reset`, `stash`, `rebase`, `merge`, [Code-Auszug entfernt], any git or gh command ending in a pipe.“). Das Briefing hatte es erlaubt.
- Konflikte beim Rebase auf `main` (Rebase-Probe 2026-10-30, `evidence-nov1/conflicts.md`): Mit #26 Task 1 („model call record and Session counter (format)“) kollidieren der Kopfkommentar von `packages/service-kit/src/logger.ts`, die Logzeile in `.claude/rules/platform.md` und `packages/service-kit/README.md`; mit #26 Task 2 („retry and flaky list in the test targets, owner stack targets“) der Absatz zum Build in `services/detection/README.md`; in `.semgrepignore` treffen die Blöcke von #26 Task 1, #26 Task 2 und diesem PR unter „Frozen tests“ zusammen (alle Blöcke und Pfade behalten). `segmentId` in [Code-Auszug entfernt] mergt ohne Konflikt als [Code-Auszug entfernt] und wird von Hand [Code-Auszug entfernt], weil nach #26 jede Segment-Id (`s-<Ziffern>`) ein gültiges Label ist. Die aufgelösten Dateien liegen als `evidence-nov1/27-3-on-main-after-26.patch` bereit. Danach kommt ein Commit dazu: `compose.dev.yml` hängt `packages/contracts/src` ein, README und `platform.md` nennen es (`evidence-nov1/27-3-compose-dev-contracts.patch`).

<details><summary><b>Belegt durch</b></summary>

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| AC5 neue Session: neue Id, 0 Segmente, 900 s Restlebensdauer | 2a | `services/detection/features/session.feature` („Creating a Session returns a new id with zero Segments and 15 minutes to live“) | ✓ [Code-Auszug entfernt] → 404 |
| AC6 angenommenes Segment erneuert die Lebensdauer jedes Schlüssels; Zustand zeigt Anzahl und letzte Id | 2a | `session.feature` („An accepted Segment renews the lifetime of every key of the Session“) | ✓ [Code-Auszug entfernt] → 404 |
| AC7 nach Ablauf ist die Session unbekannt und kein Schlüssel bleibt | 2a | `session.feature` („When the lifetime after the last Segment has run out, …“) | ✓ [Code-Auszug entfernt] → 404 |
| AC8 + AC12 vertragswidriges Segment: Feld genannt, nichts gespeichert, Lebensdauer nicht erneuert, kein Wort im Log | 2a | `session.feature` (Outline „A Segment with <defect> is rejected naming "<field>" …“: `overlap`, `speaker` als Zahl, `finalizedAt` vor `end`, Name als `speaker`) | ✓ [Code-Auszug entfernt] → 404 |
| AC9 aufsteigende Ids, auch über `s-9999` hinaus | 2a | `session.feature` (Outline „After Segment <last>, the service accepts Segment <next>“) | ✓ [Code-Auszug entfernt] → 404 |
| AC9 Duplikat und falsche Reihenfolge abgewiesen, nichts gespeichert, Lebensdauer nicht erneuert | 2a | `session.feature` (Outline „After Segment <last>, the service rejects Segment <next> …“; Vergleich gegen das letzte angenommene Segment und Schritt zur Lebensdauer nach deinen Entsperrungen) | ✓ [Code-Auszug entfernt] → 404 (Schritt zur Lebensdauer: Nachtrag, wird mit dem Neuaufnehmen auf `main` erfasst) |
| AC9 fremde `sessionId` abgewiesen, nichts gespeichert | 2a | `session.feature` („A Segment of another Session is rejected and nothing is stored“) | ✓ [Code-Auszug entfernt] → 404 |
| AC9 / AC6 angenommenes Segment liegt in einem Schlüssel der Session (Nachtrag, Mutant M1: „XADD ohne Segmentfeld“) | 2a | `session.feature` („An accepted Segment is stored in a Redis key of the Session“) | Nachtrag nach dem Rotlauf; wird mit dem Neuaufnehmen auf `main` erfasst |
| AC10 nie erzeugte und abgelaufene Session: „Session unknown“, keine wird angelegt | 2a | `session.feature` („… for a Session that never existed …“, „… for an expired Session … does not revive it“) | ✓ [Code-Auszug entfernt] → 404 |
| AC11 Redis ohne Persistenz ([Code-Auszug entfernt], tmpfs, kein Volume) | 2a | `session.feature` („The Redis that holds Sessions keeps nothing on disk“) | — grün auf der Basis (seit T1), Regressionsschutz |
| AC12 ein Event `segment.accepted` mit Session- und Segment-Id, kein Wort, kein Label | 2a | `session.feature` („Accepting a Segment logs one event …“) | ✓ [Code-Auszug entfernt] → 404 |
| AC12 abgewiesenes Segment loggt kein `segment.accepted`, kein Wort, kein Label (Nachtrag, Mutant M13: „`segment.accepted` vor dem Ergebnis“) | 2a | `session.feature` („A rejected Segment logs no "segment.accepted" event …“) | Nachtrag nach dem Rotlauf; wird mit dem Neuaufnehmen auf `main` erfasst |
| AC13 Session-Routes nicht über die Edge erreichbar | 3 | `tests/api/features/segment-seam.feature` (Outline „<method> <path> answers 404 at the edge and reaches no service“, 4 Fälle) | — grün auf der Basis, Regressionsschutz (Catch-all der Edge, [Code-Auszug entfernt]) |
| AC19 Byte-Budget je Session, [Code-Auszug entfernt], Index [Code-Auszug entfernt] nur Ids, läuft mit der spätesten Session ab (Nachtrag 3) | 2a | `session.feature` (5 Szenarien `@ac-19`: „no room for another Session“, abgelaufene zählen nicht, genau am Budget angenommen, 1 Byte darüber „Session full“ ohne Speichern und ohne Verlängerung, Index nur Ids und Ablauf mit der spätesten Session) | Nachtrag nach dem Rotlauf; wird mit dem Neuaufnehmen auf `main` erfasst |
| AC13 aus deiner Sicht („The Session routes are not reachable through the edge.“) | Abnahme | `tests/acceptance/features/27/segment-seam.feature` (2 Fälle), Kanarienvogel `tests/acceptance/canaries/27.json` | — kein Teststand |
| Tor 1 (privates Repo) Lebensdauer: [Code-Auszug entfernt] ganze Sekunden ab 1 | 1 | `services/detection/src/config.session.test.ts` („loadConfig, Session lifetime“, 8 Fälle) | ✓ 8 von 8 scheitern (`sessionLifetimeSeconds` undefiniert) |

AC5, AC8 und AC10 (Zeilen oben) liegen nach deiner Tor-1-Entscheidung (Tor 1 (privates Repo), „Beleg an Tor 2“: „AC5, AC8 und AC10 liegen auf Stufe 2a (der Stufe-3-Client erreicht nur die Edge).“) auf Stufe 2a statt 3, weil der Stufe-3-Client nur die Edge erreicht. Rotläufe auf `task/27-1` (Ersatzbasis) mit sha256 im Manifest: `session.feature` 20 Szenarien, 16 rot, alle an der ersten Anfrage. Grün blieben die 3 Readiness-Szenarien von #25 (T1, Walking skeleton) und AC11 („The Redis instance that holds Sessions runs without persistence“). `config.session.test.ts` scheitert 8 von 8; `tools/classify_red_reason.py` stimmt zu. [Kontodetail entfernt] Das Manifest nennt noch 16 von 20, aufgenommen vor der zweiten und dritten Entsperrung. Am Push-Tag wird der Rotlauf auf `main` neu aufgenommen und ins Manifest geschrieben.

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

🤖 Generated with [Claude Code](https://claude.com/claude-code)
