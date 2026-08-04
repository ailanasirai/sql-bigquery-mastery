# SQL & BigQuery Mastery

![SQL](https://img.shields.io/badge/SQL-BigQuery-blue) ![Python](https://img.shields.io/badge/Python-google--cloud--bigquery-yellow) ![Status](https://img.shields.io/badge/Status-In%20Progress-brightgreen)

A hands-on SQL and Google BigQuery learning journey, built entirely on real, production-scale public datasets rather than toy data — Chicago crime and taxi records, global air quality readings, Stack Overflow's full Q&A archive, GitHub's public repo metadata, and World Bank education statistics.

## Repository Structure

```
sql-bigquery-mastery/
│
├── intro-to-sql/          → SQL fundamentals: SELECT, WHERE, GROUP BY, HAVING,
│                             ORDER BY, CTEs (WITH/AS), JOINs
│
└── advanced-sql/          → JOIN types, window functions, nested/repeated data,
                              query efficiency at scale
```

## Workflow / Architecture

Every exercise in this repo follows the same querying pipeline:

```mermaid
flowchart LR
    A[BigQuery Client] --> B[Dataset Reference]
    B --> C[Table Reference]
    C --> D[Schema Inspection]
    D --> E[SQL Query]
    E --> F[Query Job w/ Byte Quota]
    F --> G[Pandas DataFrame]
    G --> H[Insight / Answer]
```

**Why this matters:** step D (schema inspection) is done *before* every query — column names and types are never assumed, only confirmed. Step F applies a billing quota (`maximum_bytes_billed`) on every query, since these are multi-terabyte public datasets and uncontrolled queries can be costly.

## Courses

| Course | Folder | What it covers | Status |
|---|---|---|---|
| [Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) | [`intro-to-sql/`](./intro-to-sql) | Core querying fundamentals across 6 lessons | ✅ Complete |
| [Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | [`advanced-sql/`](./advanced-sql) | JOIN correctness, window functions, nested data, efficiency | ✅ Complete |

## Tech Stack

| Tool | Role |
|---|---|
| **Python** | Orchestration via `google-cloud-bigquery` client |
| **Google BigQuery** | Querying at production scale (BigQuery Public Datasets) |
| **Kaggle Notebooks** | Execution environment |
| **pandas** | Post-query analysis via `.to_dataframe()` |

## Key Learnings

| Area | What I Can Now Do |
|---|---|
| **Core Querying** | Filter with `WHERE`, aggregate with `GROUP BY`/`HAVING`, rank with `ORDER BY` |
| **Schema-First Thinking** | Never assume a column's name or type — always inspect `table.schema` before querying |
| **CTEs** | Use `WITH` to pre-filter large tables before the real aggregation runs, cutting scanned data |
| **JOINs** | Choose the correct JOIN type deliberately — `INNER` silently drops unmatched rows, `LEFT`/`FULL` preserve them |
| **Window Functions** | Use `OVER()`, `PARTITION BY`, `RANK()`, and `LAG()` to compute across related rows without collapsing them |
| **Nested/Repeated Data** | Access nested fields via dot notation, flatten repeated arrays with `UNNEST()` |
| **Query Efficiency** | Judge which queries deserve optimization based on execution frequency and data growth, not just complexity |

## Certificates

| Course | Certificate |
|---|---|
| Intro to SQL | [View](./intro-to-sql/certificate.png) |
| Advanced SQL | [View](./advanced-sql/certificate.png) |
|---|---|
| Intro to SQL | *(added once available)* |
| Advanced SQL | *(added once available)* |
