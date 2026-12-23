# Wiki — Large-Scale Data Ingestion & Database Optimization

An individual academic project exploring how to ingest, organize, and query Wikipedia data at scale with Python and MongoDB.

**Completed:** October–November 2026  
**Project type:** Portfolio case study  
**Technologies:** Python · XML streaming · MongoDB · Batch writes · Compound indexing

## Project overview

The persistence course project challenged students to formulate their own questions about a large dataset. I chose Wikipedia and built a streaming ingestion pipeline for a dataset too large to comfortably load into memory at once. I also extracted film-related documents and explored how MongoDB indexing could improve ranked queries over millions of articles.

```text
Wikipedia XML dump
  → Incremental XML parsing and article filtering
  → Batched writes to MongoDB
  → Film-related document subset
  → Ranked queries and execution-plan analysis
```

## Recorded results

| Metric | Historical result |
| --- | ---: |
| Wikipedia page elements processed | 25.9 million |
| Article documents retained | 7.25 million |
| Film documents extracted | 166,715 |
| Recorded ingestion time | 54.1 minutes |

The ingestion pipeline used incremental XML parsing and batched MongoDB writes to process the source dump without holding the entire XML document in memory.

## Query optimization

I compared MongoDB execution plans for the same top-25 ranked query before and after creating a partial compound index.

| Query plan | Documents examined |
| --- | ---: |
| Collection scan | 7,249,099 |
| Partial compound index | 25 |

The index reduced documents examined by approximately **290,000×** while returning the same top-25 results. This is a reduction in documents examined, not a measured wall-clock speedup. The figures come from historical execution-plan outputs.

## Engineering takeaways

- Stream large XML inputs instead of building an in-memory representation of the full dataset.
- Batch database writes to reduce per-document insertion overhead.
- Use execution plans to evaluate indexing decisions rather than judging performance from query results alone.
- Design indexes around actual query patterns and compare results before and after optimization.

## Reproducibility and scope

This repository documents the completed academic project rather than providing a runnable implementation. The original Wikipedia dump (approximately 25 GB) was removed after coursework to reclaim storage, and the historical ingestion run has not been reproduced here. The figures above are drawn from original project records and saved MongoDB execution plans; source code and supporting artifacts have not yet been curated for this repository.

No raw dataset, populated database, or bulk Wikipedia content is redistributed here.
