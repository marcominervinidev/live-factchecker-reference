# PR #178: docs(docs): ADR 0013 accounts, tenants and quota (#55)

**Geschlossen, nicht gemergt** · geschlossen am 16. November 2026 · **+1258 / −11** Zeilen in 7 Dateien · Branch `docs/adr-konten`

[← Alle Pull Requests](README.md) · [HTML-Fassung](178-adr-0013-accounts-tenants-and-quota-55.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** (nur Dokumente; kein Code liest sie) · Wirkradius: **breit** (legt Konten, Anmeldung, Abo und Kontingent für alle späteren Tickets fest) · Nutzen: **hoch** (#55 ist damit entschieden und nachlesbar)
> **Empfohlene Review-Tiefe:** das ADR ganz lesen (etwa 2.850 Wörter), die Nachträge überfliegen

**Ticket:** #55 („Konten, Mandanten und Abrechnungsmechanik“) · Wayfinder-Grilling, 17 Fragen in drei Runden · kein Code, keine Abnahmefälle

## Für Marco: Review-Leitfaden

**Was und warum:** ADR 0013 schreibt deine 17 Antworten aus #55 in eine Entscheidung. Auftrag aus Runde 3, Q17 (Marco, 2026-11-05, „q17ja“): „Schreibe ich aus Q1 bis Q16 den ADR-Entwurf „Konten, Mandanten und Kontingent“ als PR, mit den Nachträgen zu `docs/spec/clients.md` 3 und `docs/architecture.md` 3 und 5, und lege für den Nebel die Tickets unten an?“ Die Nebel-Tickets sind #176 (Store-Abgleich) und #177 (Tarifzahlen und Nachkauf); die zwei Rechtsfragen stehen als Kommentar in #61.

```text
docs/adr/0013-konten-mandanten-und-kontingent.md   die Entscheidung, jede Frage im Wortlaut
docs/spec/clients.md (Abschnitt 3)                 Anmeldung, erste WebSocket-Nachricht, Restminuten
docs/architecture.md (1, 3, 4, 5, Stand-Zeile)     „offen, #55“ ersetzt durch die Entscheidung
docs/schaubilder/055-…-runde-1..3.html + README    die drei Entscheidungsseiten als lokale Kopien
```

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:**

- [ ] **1. Meint „Rand des Backends“ im ADR den Dienst, der die WebSocket-Verbindung annimmt, und nicht den Edge (Caddy)?** Empfehlung: ja; welcher Dienst das ist, entscheidet #58.
- [ ] **2. Bleibt die Kündigung über die Stripe-API als „nicht bestätigt“ stehen und wird vor dem Bau im Testmodus von Stripe geprüft?** Empfehlung: ja.
- [ ] **3. Gehört die Berechtigung zur Tabelle Konto, sodass es bei vier Tabellen bleibt** Empfehlung: ja.

*[Abschnitte entfernt: Arbeitsdetails, Code-Rundgang]*
