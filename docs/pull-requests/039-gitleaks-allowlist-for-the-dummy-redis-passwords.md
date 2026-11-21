# PR #39: ci(ci): gitleaks allowlist for the dummy Redis passwords in the frozen tests of #25

**Gemergt** · gemergt am 27. Oktober 2026 · **+6 / −0** Zeilen in 1 Dateien · Branch `ci/gitleaks-test-dummies`

[← Alle Pull Requests](README.md) · [HTML-Fassung](039-gitleaks-allowlist-for-the-dummy-redis-passwords.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

> **Merge-Gefahr:** Risiko **mittel** · **revertibel** · Wirkradius: **System** (Geheimnis-Scan aller PRs) · Nutzen: **hoch** (alle PRs sind sonst rot)

**Ticket:** #25 · **Task:** Voraussetzung · **Urteile:** keine

## Für Marco: Review-Leitfaden

**Was und warum:** gitleaks scannt die ganze Historie aller Branches. Der Archiv-Branch `frozen/25` enthält Test-Attrappen für Redis-Passwörter (`pw-25-…`, `hunter-25-…`); seitdem ist jeder PR rot. Die Ausnahme gilt nur, wenn **beides** zutrifft: Testdatei unter `services/` oder `packages/` **und** Wert mit diesem Präfix. Du hast Vorschlag A am 2026-10-27 freigegeben.

*[Abschnitt entfernt: Code-Rundgang]*

**Deine Entscheidungen:** keine neuen.
