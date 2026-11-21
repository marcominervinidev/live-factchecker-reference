# PR #131: feat(platform): detection image behind the Caddy edge, stage 3 via edge, acceptance runner

**Gemergt** · gemergt am 2. November 2026 · **+2177 / −36** Zeilen in 44 Dateien · Branch `task/25-3`

[← Alle Pull Requests](README.md) · [HTML-Fassung](131-detection-image-behind-the-caddy-edge-stage-3-vi.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **hoch** · **nicht revertibel** (neuer Pflicht-Check `third-party-images` in [Code-Auszug entfernt], nach außen sichtbare Edge-Routen, [Sicherheitsdetail entfernt]) · Wirkradius: **System** (jeder PR läuft ab jetzt über Image-Build, Edge und Stage 3; jeder spätere Dienst kopiert Dockerfile und Compose-Block) · Nutzen: **hoch** (Inkrementziel: der Walking Skeleton antwortet über die Edge, T1 bekommt seinen ersten Abnahmelauf)
> **Empfohlene Review-Tiefe:** gezielt die genannten Stellen

**Ticket:** #25 · **Task:** 3 von 3 · **Urteile:** 3 passt, 1 passt nicht (der Kanarienvogel), 0 unklar, Kanarienvogel erkannt (Kommentar unten)

*[Abschnitt entfernt: Arbeitsdetails]*

## Für Marco: Review-Leitfaden

**Was und warum:** Der Erkennungsdienst läuft jetzt als gebautes Image hinter einer Edge, die nur die Health-Routen per HTTPS durchlässt. Stufe 3 und der Abnahme-Runner fragen den Stack nur über die Edge.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [x] **1. Pflicht-Gate `third-party-images` in `pr.yml` (R2, aus Security-Befund S1) gegen den Ticket-Text „No workflow file changes“.** Empfehlung: **behalten** (blockiert nur fixbare CRITICAL; nachts HIGH und CRITICAL als Bericht, bis zum Rebase von #68 nur im Rohlog des Jobs, siehe Gesamtreview W7 unten).
- [x] [Sicherheitsdetail entfernt]
- [x] **3. W6 nur teilweise gelöst: soll `tests/api/steps/edge.steps.ts` später geöffnet werden (#44)?** Empfehlung: **ja, in #44**, nach Ticketschluss, wenn das Einfrieren endet.
- [x] **4. Änderung am Owner-Skill `.claude/skills/new-service/SKILL.md` (Schritte 7 und 8, dazu 1 und 10).** Empfehlung: **freigeben**.
- [x] **5. Größe: 333 Produktionszeilen statt geschätzter 110 (Warnung ab 400).** Empfehlung: **so annehmen**.

**Abweichungen vom Ticket:**

- Workflow-Dateien geändert (`pr.yml`, `nightly.yml`, dazu `dependabot.yml`) trotz „No workflow file changes“: Entscheidung 1.
- Dockerfile mit Build- und Laufzeitstufe statt „dev and runtime“: folgt deiner Entscheidung vom 2026-10-28 (Kommentar im Ticket), festgehalten als ADR-0011-Nachtrag.
- [Sicherheitsdetail entfernt]
- W6 nur teilweise (Entscheidung 3); W3, W4, W8 des Architektur-Reviews sind nach #44 verschoben.
- [Kontodetail entfernt] Die Implementierer haben die Pflicht-Checks von Hand in der Toolbox (das Ziel `make ci-local` kommt erst mit #68) und den Stack lokal laufen lassen; der erste echte CI-Lauf ist der nach dem Push. Der PR bleibt Draft, bis [Code-Auszug entfernt] grün sind.
- Langsame Abnahmeläufe (einmal über 600 s) kamen vom Mac, der eingeschlafen war; seitdem hat jede Phase von [Code-Auszug entfernt] ein Zeitlimit, `ci-stack-up` ebenso ([Code-Auszug entfernt], 600 s).
- Rebase am 2026-11-02 auf `main` 4a669378 ohne Konflikte (33 Commits). Der Rotlauf von Stufe 3 ist auf diesem `main` neu aufgenommen: `edge.feature` plus Steps und Lockfile aus diesem PR, Stack von `main` ohne Edge, 7 von 7 Szenarien rot mit einer klaren Fehlermeldung (fehlendes Verhalten), wie zuvor auf 23b2b12.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*

<details><summary><b>Belegt durch</b></summary>

Task 3 deckt AC8 und AC9 ab; AC1 bis AC7 und AC10 bis AC12 sind mit Task 1 (#40) und Task 2 (#45) belegt.

| Kriterium | Stufe | Test | Rot auf Basis |
|---|---|---|---|
| @ac-8 | 3 | `tests/api/features/edge.feature` („&lt;path&gt; of the detection service answers 200 through the edge over HTTPS“, Beispiele: die Health-Routen), Steps `tests/api/steps/edge.steps.ts` | ✓ (23b2b12 plus eingefrorene Task-3-Dateien, Exit 2: 7 von 7 Szenarien rot mit einer klaren Fehlermeldung, fehlendes Verhalten) |
| @ac-9 | 3 | `tests/api/features/edge.feature` („&lt;path&gt; is not routed and answers 404 at the edge“, Beispiele: Pfade außerhalb der Health-Routen) | ✓ (derselbe Rotlauf) |
| @ac-8 (Abnahme) | Abnahmefall, keine Stufe | `tests/acceptance/features/25/walking-skeleton.feature` („The detection service reports "running" through the edge“) | – |
| @ac-8 @ac-6 (Abnahme) | Abnahmefall, keine Stufe | dieselbe Datei („The detection service reports "ready" through the edge and names Redis ok“) | – |
| @ac-9 (Abnahme) | Abnahmefall, keine Stufe | dieselbe Datei („A path the edge does not know answers 404“), Steps `tests/acceptance/steps/owner.steps.ts` | – |
| Kanarienvogel | Abnahmefall, keine Stufe | `tests/acceptance/canaries/25.json` („/health should return 200“, falsch nach AC9) | – |

</details>

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
