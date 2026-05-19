# LEANX Scraper

Rate-limited, robots.txt-aware scraper for [leanx.eu](https://leanx.eu), feeding the **HARMONIA-Bench** dataset.

## Principles

- 1 req/s (conservative rate limit)
- Identified user-agent: `Harmonia-Bench-Research/0.1 (academic; contact: fenocimateus@gmail.com)`
- Persistent cache in `benchmark/modules/<module>/raw/` — zero re-fetches
- Graceful failure on HTTP errors (exponential backoff)
- Structured JSONL logs for auditability

## Inputs / Outputs

- **Input**: list of modules to collect (`FI`, `MM`, `PP`)
- **Output**: one parquet per table in `benchmark/modules/<module>/raw/<table>.parquet`

## TODO

- [ ] Map HTML structure of the site
- [ ] Map route: table listing per module
- [ ] Map route: table detail with columns
- [ ] Implement async scraper using `httpx` + `tenacity`
- [ ] Implement hash-based deduplication
- [ ] Validate output on a 10-table manual sample
