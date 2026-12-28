# Sample draft (for trying veripaper)

This file is a labeled smoke test, not a real paper. It contains one
real citation and one fabricated DOI so you can see both outcomes.

Transformers use self-attention to model dependencies between positions
in a sequence (Vaswani et al., 2017, doi:10.48550/arXiv.1706.03762).

A follow-up study reportedly improved accuracy by 42% on every benchmark
(doi:10.9999/fabricated.example.0000). That DOI is invented for this
example — veripaper should flag it as not found.

Run:

```bash
python -m veripaper ground examples/draft.md --out report.md
```
