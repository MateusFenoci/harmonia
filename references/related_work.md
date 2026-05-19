# Related Work — Reading Notes

> Spreadsheet of read papers with abstract, contribution, and how each differs from ours.
> Target: 30-40 papers by end of Phase 1.

## Suggested entry format

```
### [AuthorYear] Title
- **Venue**: ICDE 2021 / SIGMOD 2020 / etc.
- **Citation**: bibtex key (sync with paper/references.bib)
- **Contribution**: 2-3 sentences
- **How it differs from ours**: 1-2 sentences
- **Relevance**: high/medium/low
```

---

## 1. Schema Matching and Integration

### [Rahm2001] A Survey of Approaches to Automatic Schema Matching
- **Venue**: VLDB Journal 2001
- **Citation**: `Rahm2001SchemaMatching`
- **Contribution**: Classical taxonomy of schema matching (linguistic, instance-based, hybrid).
- **How it differs from ours**: does not cover embeddings or LLMs; used as theoretical foundation.
- **Relevance**: high

### [Koutras2021] Valentine: Evaluating Matching Techniques
- **Venue**: ICDE 2021
- **Citation**: `Koutras2021Valentine`
- **Contribution**: unified schema matching benchmark with 14 methods.
- **How it differs from ours**: focuses on generic schemas, no SAP multilingualism, no LLMs.
- **Relevance**: high — methodological benchmark reference.

<!-- TODO: COMA, Cupid, SemProp, Marcello -->

## 2. Embedding-Based Approaches

### [Cappuzzo2020] EmbDI: Heterogeneous Relational Embeddings
- **Venue**: SIGMOD 2020
- **Contribution**: table embeddings treating relations as a graph.
- **How it differs from ours**: focuses on table values, not metadata/descriptions.
- **Relevance**: medium

### [Reimers2019] Sentence-BERT
- **Venue**: EMNLP 2019
- **Contribution**: siamese architecture for sentence embeddings.
- **How it differs from ours**: backbone we use; not metadata-specific.
- **Relevance**: high — basis of our method.

<!-- TODO: multilingual-e5, LaBSE, mpnet -->

## 3. LLMs for Tabular Data

<!-- TODO: TabLLM, Table-GPT, TURL, TaBERT -->

## 4. ERP and Industrial Integration

> **Note**: academic literature is sparse. Search:
> - SAP whitepapers + Databricks blog
> - Snowflake / Microsoft Fabric whitepapers on ERP integration
> - CIDR (Conference on Innovative Data Systems Research) channels

<!-- TODO -->

## 5. Acronym and Abbreviation Disambiguation

<!-- TODO: BioBERT, MetaMap, biomedical acronym expansion -->

## 6. Lakehouse and Medallion Architecture

### [Armbrust2020] Delta Lake
- **Venue**: VLDB 2020
- **Citation**: `Armbrust2020DeltaLake`
- **Contribution**: ACID on data lakes via Delta tables.
- **How it differs from ours**: infrastructure, not metadata harmonization.
- **Relevance**: medium — deployment context.

<!-- TODO: Lakehouse paper (CIDR 2021), Unity Catalog -->
