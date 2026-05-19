# Experiments

Reproducible code for every experiment in the paper.

## Layout

```
experiments/
├── baselines/         Comparison methods
│   ├── lexical.py            Jaccard, Levenshtein, TF-IDF
│   ├── embedding.py          MiniLM, mpnet, multilingual-e5, LaBSE
│   ├── schema_match.py       COMA-style (name + type + structure)
│   └── llm_zeroshot.py       Claude/GPT directly on raw description
├── method/            Proposed pipeline
│   ├── preprocessing.py      Radical PT-BR cleaning + lemmatization
│   ├── embedding.py          Multilingual embeddings
│   ├── clustering.py         Similarity- and frequency-based clustering
│   ├── rag_leanx.py          Retrieval over LEANX
│   └── business_namer.py     Business-name generation via LLM
├── ablations/         Ablation studies (remove each stage)
├── evaluation/        Metrics
│   ├── metrics_matching.py   P/R/F1/MRR for Task 1
│   ├── metrics_naming.py     BERTScore/BLEU/ROUGE for Task 2
│   ├── cost_analysis.py      Latency, tokens, $/1k columns
│   └── human_eval.py         Likert protocol + Cohen's kappa
├── configs/           Configuration YAMLs (Hydra-friendly)
└── utils/             I/O, logging, seeds
```

## Conventions

- Every script accepts `--config <yaml>` and writes results to `experiments/results/<run_id>/`
- Fixed seeds: `SEED=42` in numpy/torch/random
- Structured logging (JSON Lines) for downstream analysis
- Metrics reported as mean ± stddev over **5 seeds**

## Reproduction

```bash
# Reproduce the paper's main table
make reproduce-main

# Reproduce ablations
make reproduce-ablations

# Reproduce cost analysis
make reproduce-cost
```
