# HARMONIA

> **Semantic Harmonization of SAP Metadata for Industrial Lakehouses**
>
> Hybrid pipeline (multilingual embeddings + LLMs) and the public **HARMONIA-Bench** benchmark for SAP column-metadata harmonization. Targeting **IEEE ICDE 2027** — Industry & Application Track.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![Benchmark: CC-BY 4.0](https://img.shields.io/badge/Benchmark-CC--BY--4.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status: WIP](https://img.shields.io/badge/Status-WIP-orange.svg)](#status)

## What is HARMONIA?

SAP ERPs power data operations in most Fortune 500 industrial companies, yet their column-level metadata is fragmented across heterogeneous sources (ECC, BW, HANA), encoded in technical German acronyms, and routinely mixed with auto-generated multilingual descriptions. This noise propagates through Medallion-style lakehouses, degrading data discovery and business catalog quality.

This repository delivers two artifacts:

- **HARMONIA** — a hybrid pipeline combining SAP-aware preprocessing, multilingual sentence embeddings, frequency-aware clustering, and retrieval-augmented LLM business naming.
- **HARMONIA-Bench** — the first public benchmark for SAP metadata harmonization, derived from [leanx.eu](https://leanx.eu) and covering modules FI, MM, and PP.

## Repository layout

```
.
├── paper/                  LaTeX manuscript (IEEE conference template)
├── benchmark/              HARMONIA-Bench: public SAP metadata benchmark
│   ├── leanx_scraper/      Rate-limited scraper for leanx.eu
│   ├── modules/{fi,mm,pp}/ Per-module SAP tables
│   ├── processed/          Cleaned / translated versions
│   └── gold_standard/      Equivalence annotations (cross-ref + LLM + human)
├── experiments/            Reproducible experiment code
│   ├── baselines/          Lexical, embedding, schema matching, LLM zero-shot
│   ├── method/             Proposed pipeline (preproc + embed + RAG + LLM)
│   ├── ablations/          Ablation studies
│   ├── evaluation/         Metrics and error analysis
│   └── configs/            Configuration YAMLs
├── references/             Annotated bibliography
├── scripts/                Utilities (LaTeX build, figure generation, etc.)
└── notebooks/exploratory/  Exploratory notebooks
```

## Quickstart

```bash
# Environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download pt_core_news_sm

# Build the paper
cd paper && latexmk -pdf main.tex
```

## Status

**Phase 1 — Foundation** (literature review + benchmark design). Target submission: **October 2026**. Detailed roadmap is intentionally kept private; track public progress via [GitHub Issues](https://github.com/MateusFenoci/harmonia/issues).

## Citation

If you use HARMONIA or HARMONIA-Bench in your research, please cite:

```bibtex
@inproceedings{Fenoci2027Harmonia,
  author    = {Fenoci, Mateus and Calais, Pedro},
  title     = {{HARMONIA}: Semantic Harmonization of {SAP} Metadata for Industrial Lakehouses},
  booktitle = {Proceedings of the IEEE International Conference on Data Engineering (ICDE)},
  year      = {2027},
  note      = {To appear}
}
```

## Contributing

Branch model follows **git flow**:

- `main` — released versions only
- `develop` — integration branch
- `feature/<short-english-description>` — new work, branched from `develop`
- `release/<version>` — release preparation
- `hotfix/<short-english-description>` — production fixes

Issues and pull requests welcome. Please base PRs on `develop`.

## License

- **Code**: [MIT](LICENSE.md)
- **Benchmark (HARMONIA-Bench)**: [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) (derived from [leanx.eu](https://leanx.eu), public use)
- **Paper text**: IEEE copyright upon acceptance

## Authors

- **Mateus Fenoci** — primary author · `fenocimateus@gmail.com`
- **Pedro Calais** — co-author · [UFMG/DCC](https://www.dcc.ufmg.br)
