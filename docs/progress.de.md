# Fortschritt des privaten Projekts

[English](progress.md) · **Deutsch**

Dieses Repository ist eine bereinigte Kopie eines privaten Projekts. **Sein Code zeigt weiter den Stand vom
2026-11-20.** Diese Seite sagt, was das private Projekt seitdem gebaut hat, bis zum 2026-12-30. Nichts davon steht
schon im Code dieser Kopie; der nächste Abgleich bringt es. Die Begriffe sind in `CONTEXT.md` definiert; einige neuere
kommen mit dem nächsten Abgleich.

## Was heute funktioniert

Am 2026-11-20 konnte das Produkt aus Segmenten Turns bauen, seine Ticks planen und Claim Extractor und Topic Extractor
gegen ein Mock-Modell laufen lassen. Heute geht ein Claim den ganzen Weg bis zur Karte mit Urteil:

```mermaid
flowchart LR
  input["Input<br/>Audio oder Transkript"] --> stt["Spracherkennung<br/>mit Diarisierung"]
  stt -->|Segmente| turns["Turn-Bildung<br/>und Ticks"]
  turns --> ce["Claim Extractor"]
  turns --> te["Topic Extractor"]
  ce -->|Candidates| res["Resolver"]
  ce -->|Claims| ver["Verifier"]
  res -->|Claims| ver
  ver -->|angenommene Claims| cards["Karten je Session"]
  cards --> check["Prüfung gegen Quellen"]
  check -->|Urteil| cards
  cards --> page["Lokaler Viewer"]
  cards -.-> client["Client"]

  classDef built fill:#dcfce7,stroke:#15803d,color:#14532d
  classDef branch fill:#fef9c3,stroke:#a16207,color:#713f12
  classDef later fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-dasharray: 5 4
  class turns,ce,te,res,ver,cards,check,page built
  class stt branch
  class input,client later
```

Grün: im privaten Projekt gemergt. Gelb: auf einem Branch gebaut, noch nicht gemergt. Gestrichelt: entschieden, nicht
gebaut.

| Teil | Was er jetzt tut |
|---|---|
| Resolver | Macht aus einem Candidate mit einem Modellaufruf einen Claim oder verwirft ihn. |
| Verifier | Entscheidet je Claim, ob er prüfbar und von öffentlichem Belang ist, bevor seine Karte erscheint. |
| Modelladapter | Ruft ein echtes Modell hinter einem Port auf und hält Tokens und Kosten je Aufruf fest. Hinter demselben Port steht ein Mock. |
| Prüfung | Jeder Claim, den der Verifier annimmt, bekommt eine Karte. Ein Claim mit niedriger Prüfwürdigkeit bekommt eine Einschätzung. Die anderen bekommen Suchanfragen, Belege aus einer Websuche hinter einem Port und ein Urteil, das seine Belege nennt. |
| Namensmaske | In einer Prüfung wird der Name eines privaten Sprechers, und der eines öffentlichen Sprechers ohne sichere Zuordnung, durch ein Rollenwort ersetzt, bevor eine Suchanfrage entsteht. |
| Datenschutzsperre | Die direkte Modell-API und die Websuche laufen nur in einem angemeldeten Golden-Set-Lauf. Kein Gesprächstext erreicht ein Modell, bevor es einen EU-Endpunkt gibt. |
| Lokaler Viewer | Spielt einen aufgezeichneten Ausschnitt ab und zeigt Transkript, Claims, Topics und Karten, während er läuft. Nur auf dem eigenen Rechner erreichbar. |
| Live-Spracherkennung (noch nicht gemergt) | Ein Erkenner hinter einem Port, mit Mock, und Tab-Ton als Live-Transkript im lokalen Viewer. |

## Zahlen

| | 2026-11-20 (diese Kopie) | 2026-12-30 (privates Projekt, gemergt) |
|---|---|---|
| Tests, mit demselben Werkzeug gezählt | 955 | 2.931, davon 92 % Unit-Tests |
| Architekturentscheidungen (ADR) | 13 | 16 |
| Eingefrorene Test-Manifeste | 8 | 48 |
| Hooks für die Agenten | 12 | 13 |
| Skills | 12 | 13 |
| Gemergte Pull Requests seit der Kopie | | 23 |

Das Werkzeug zählt Testfälle im Quelltext. Das README dieser Kopie nennt 1.571 Unit-Tests, weil es ausgeführte Tests
zählt und ein Fall im Quelltext viele Male laufen kann. Die Zahlen der rechten Spalte wurden am 2026-12-30 im privaten
Projekt gezählt. Aus dieser Kopie lassen sie sich nicht nachrechnen.

## Was sich am Arbeitssystem geändert hat

- **Ein Werkzeug sperrt die Tests.** Besteht ein Testdesign beim Kritiker, sperrt ein Werkzeug es in einem Commit und
  hält die Hashes fest. Ein geschlossenes Ticket hebt die Sperre über ein Datum im Manifest auf.
- **Die wöchentliche Retro liest jetzt einen Bericht.** Er entsteht jede Woche aus den Agenten-Logs und enthält deren
  Text nicht. Die Retro darf höchstens fünf neue Änderungen vorschlagen; Angenommenes geht vor.
- **Eine Leck-Prüfung für diese Kopie.** Ein Werkzeug durchsucht einen Baum, der öffentlich werden soll, nach Namen,
  Zitaten, privaten Links und Pfaden und sperrt im Zweifel. Der nächste Abgleich dieses Repositorys läuft darüber.
- **Weniger Lesen für den Owner.** Am zweiten Tor liest der Owner eine Entscheidungsseite und die Urteile der Reviewer,
  nicht den Diff. Pull Requests mit niedrigem oder mittlerem Risiko mergt die Hauptsession, wenn alle Prüfungen grün
  sind.

## Was als Nächstes kommt

1. Ein Modelladapter für einen EU-Endpunkt, gemessen gegen die Basislinie.
2. Das Ziel dahinter: Der Owner nutzt das Produkt live an einer Sendung, auf seinem eigenen Rechner.
3. Die Web-App als erster Client.
4. Das Abgleich-Werkzeug für dieses Repository, damit der Code hier dem privaten Projekt folgt.
