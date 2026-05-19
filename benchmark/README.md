# HARMONIA-Bench

Public benchmark for semantic harmonization of SAP metadata, derived from [leanx.eu](https://leanx.eu).

## Scope

| Module | Domain | Tables (est.) | Status |
|---|---|---|---|
| **FI** | Finance | ~2,000 | To collect |
| **MM** | Materials | ~1,500 | To collect |
| **PP** | Production | ~800 | To collect |

## Layout

```
benchmark/
├── leanx_scraper/        Rate-limited scraper (respects robots.txt)
├── modules/              Per-module raw dumps (parquet)
│   ├── fi/
│   ├── mm/
│   └── pp/
├── processed/            Normalized + PT-BR translated versions
└── gold_standard/        Equivalence annotations
    ├── cross_reference/  Layer 2 — official SAP mappings
    ├── llm_judge/        Layer 3 — LLM-as-judge
    ├── weak_supervision/ Layer 4 — Snorkel-style labeling functions
    └── human_sample/     Sampled human validation (200 pairs)
```

## Annotation strategy

Combination of **three independent signals** (never embedding similarity, to avoid circularity):

1. **Official SAP cross-reference** (LEANX + documentation) — ~40% coverage
2. **LLM-as-judge** (Claude Opus / GPT-4o) — ~50% coverage
3. **Weak supervision** (regex, German↔PT dictionary, translation) — ~10% (resolves ambiguous cases)

**Validation**: stratified sample of 200 pairs annotated by author + advisor, reporting Cohen's κ between each layer and the human one. Minimum acceptable: κ ≥ 0.6.

## Reproducibility

- Local cache in `modules/` to avoid re-scraping
- Fixed seed across all scripts (`SEED=42`)
- DOI versioning via Zenodo (after release)
- License: **CC-BY 4.0** (compatible with leanx.eu source)

## Ethical scraping

- Rate limit: 1 req/s
- Identified user-agent
- Respects `robots.txt`
- Persistent cache — zero re-fetches after initial dump
