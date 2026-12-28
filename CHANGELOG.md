# Changelog

## 0.2.0 — 2026-12-28

- README: CI/license/Python badges, bundled runnable example, quickstart
  refreshed.
- `CITATION.cff` added so the tool itself can be cited properly.
- `examples/` with a labeled sample draft and `.bib` (one real citation,
  one fabricated DOI) for a 30-second smoke test.
- Package metadata: description aligned with what the tool does today,
  project URLs added.

## 0.1.0

- Citation-existence checker: web app (runs in the browser, nothing
  uploaded) and Python pipeline (`python -m veripaper ground`).
- `.bib` CI gate: `python -m veripaper check` plus a composite GitHub
  Action (`szzxli/veripaper@main`).
- Public benchmark with per-category numbers, misses included
  (`benchmark/COMPARISON.md`).
