# MS Learn SQL Server docs — link map (Phase 1)

<!-- explainer:start -->
> Link map of the Microsoft Learn SQL Server docs (snapshot 2026-10-17), built from MicrosoftDocs/sql-docs. Imported content lives in TOOLS/SQL_Server/MS_Learn.
<!-- explainer:end -->

Scope: SQL Server docs tree on Microsoft Learn (relational-databases, database-engine, sql-server, t-sql, tools, linux). Built from the public MicrosoftDocs/sql-docs repo (TOC + every markdown cross-link). No paid API used.

Totals: 7459 pages, 45883 internal links, 7919 pages in the TOC.

## Clusters

- [Architecture & internals](1_Architecture_Internals.md) — 20 pages
- [Query performance & tuning](2_Query_Performance.md) — 200 pages
- [Indexes](3_Indexes.md) — 53 pages
- [Azure Blob & BLOB storage with SQL Server](4_Azure_Blob_and_BLOB_storage.md) — 157 pages · sub-themes: [4b](4b_Blob_subthemes.md)

## How clusters link to each other (directed link counts)

```mermaid
flowchart LR
  c1["Architecture & internals (20)"]
  c2["Query performance & tuning (200)"]
  c3["Indexes (53)"]
  c4["Azure Blob & BLOB storage with SQL Server (157)"]
  c1 -->|51| c2
  c1 -->|17| c3
  c1 -->|3| c4
  c2 -->|54| c1
  c2 -->|28| c3
  c2 -->|14| c4
  c3 -->|29| c1
  c3 -->|25| c2
  c3 -->|4| c4
  c4 -->|18| c2
  c4 -->|3| c3
```

## Overlap (pages in more than one cluster)

- Architecture & internals ∩ Query performance & tuning: 1
- Architecture & internals ∩ Indexes: 0
- Architecture & internals ∩ Azure Blob & BLOB storage with SQL Server: 0
- Query performance & tuning ∩ Indexes: 0
- Query performance & tuning ∩ Azure Blob & BLOB storage with SQL Server: 1
- Indexes ∩ Azure Blob & BLOB storage with SQL Server: 0

## Files

- `pages.csv` — every page: path, title, URL, TOC path, in/out degree, clusters
- `edges.csv` — every source→target internal link
