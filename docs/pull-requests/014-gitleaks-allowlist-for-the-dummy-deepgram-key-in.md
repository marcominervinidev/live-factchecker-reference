# PR #14: ci(ci): gitleaks allowlist for the dummy Deepgram key in the STT recorder tests

**Gemergt** · gemergt am 25. Oktober 2026 · **+9 / −0** Zeilen in 1 Dateien · Branch `ci/gitleaks-allowlist`

[← Alle Pull Requests](README.md) · [HTML-Fassung](014-gitleaks-allowlist-for-the-dummy-deepgram-key-in.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

## Merge-Gefahr
Risiko niedrig, sofort revertierbar, Wirkradius: nur der gitleaks-Schritt der Repo-Checks. Nutzen: [Code-Auszug entfernt] auf `main` wird wieder grün.

## Ticket und Task
Kein Ticket; Folge des Imports der Eval-Branches nach `main` (2026-10-25).

## Was und warum
Der Full-History-Scan auf `main` meldet einen Fund: `dg-test-…` in `evals/tools/test_stt_record.py` (Commit 44174c3, Mitschnitt-Werkzeug). Der Wert ist ein Dummy-Schlüssel der Tests, kein Credential. Die Allowlist in `.gitleaks.toml` ist auf diese Datei und dieses Präfix begrenzt; echte Schlüssel werden nie allowlistet, sondern rotiert.

*[Abschnitt entfernt: Code-Rundgang]*
