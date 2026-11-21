# PR #53: docs(process): Wayfinder maps move in, planning-repo references relinked

**Gemergt** · gemergt am 2. November 2026 · **+74 / −44** Zeilen in 20 Dateien · Branch `docs/wayfinder-maps`

[← Alle Pull Requests](README.md) · [HTML-Fassung](053-wayfinder-maps-move-in-planning-repo-references.html)

> Beschreibung eines Pull Requests aus dem privaten Projekt, veröffentlicht mit Schwärzungen: Code-Auszüge, Befehle, interne Arbeitsnotizen, Golden-Set-Inhalte und Links ins private Repository sind entfernt und als „[…entfernt]“ markiert. Verweise wie #27 meinen Issues und Pull Requests des privaten Repositorys.

---

## Why

The planning repo `live-factchecker-plan` is deleted after 2026-11-01. Its documents moved in plan #65 (now #124). What was left: the issues, the PRs, the Git history and two working rules that existed only there (map mechanics, Schaubild per grilling round).

## What

- `docs/process/wayfinder.md`: carriers, operations and the Schaubild rule for Wayfinder maps, plus how to read old ticket numbers.
- `CLAUDE.md`: the planning repo is gone; pointer to the new file.
- Relinking: [Code-Auszug entfernt] in code comments, CI, `.claude/` and process docs, the open-ticket references in `docs/architecture.md`, and URLs to plan issues now point at the transferred issues; URLs to plan files point at the tag `archive/plan-repo`. ADRs 0001–0011, specs, research and Schaubilder keep their historical numbers (READMEs say how to translate).

Out of band, already done:
- All 72 plan issues transferred here with their comments (architecture map #54, process map #104); bodies and comments relinked; `wayfinder:*` labels created.
- Tag `archive/plan-repo`: full Git history of the planning repo plus `plan-archive/` (issue mapping, the six PRs as Markdown and JSON, raw issue export).

*[Abschnitt entfernt: Code-Rundgang]*
