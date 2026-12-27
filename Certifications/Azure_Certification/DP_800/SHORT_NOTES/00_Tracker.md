# DP-800 short notes: tracker

[↑ DP-800 hub](../_index.md)

| File | Use it |
|---|---|
| [Must-know sheet](01_Must_Know_Cram.md) | night before and exam morning |
| [Domain 1: Design and develop](02_Domain1_Design_Develop.md) | 35-40 % |
| [Domain 2: Secure, optimize, deploy](03_Domain2_Secure_Optimize_Deploy.md) | 35-40 % |
| [Domain 3: AI capabilities](04_Domain3_AI.md) | 25-30 % |
| [Self-test: missed questions](05_Self_Test_Missed.md) | answer first, then click to check |

**Want the longer version?** [Detailed notes](../DETAILED_NOTES/00_Index.md)

## Map

```
DP-800
├── D1 Design and develop ......... tables · special tables · code objects · T-SQL · Copilot/MCP
├── D2 Secure, optimize, deploy ... security · identity · concurrency · tuning · CI/CD · DAB · change data
└── D3 AI ......................... models · embeddings · vector · full-text/hybrid · RAG
```

## Progress

"Missed" is the number of Udemy questions you got wrong in that topic. "Blocks" and "rows" are the full questions and summary-only rows in the question files. Tick `☐` → `☑` as you go.

| Priority | Topic | Blocks | Rows | Missed | Read | Redo Qs |
|---|---|---|---|---|---|---|
| 1 | [T-SQL: JSON, regex, window, CTE](02_Domain1_Design_Develop.md#4-advanced-t-sql-biggest-block-in-the-question-files) | 19 | 9 | 8 | ☐ | ☐ |
| 2 | [CI/CD and database projects](03_Domain2_Secure_Optimize_Deploy.md#5-cicd-with-sql-database-projects) | 12 | 0 | 8 | ☐ | ☐ |
| 3 | [Security](03_Domain2_Secure_Optimize_Deploy.md#1-security) | 13 | 1 | 6 | ☐ | ☐ |
| 4 | [Vectors and vector search](04_Domain3_AI.md#3-vectors-indexes-vector-search) | 11 | 0 | 5 | ☐ | ☐ |
| 5 | [Data API builder](03_Domain2_Secure_Optimize_Deploy.md#6-data-api-builder-dab) | 13 | 1 | 5 | ☐ | ☐ |
| 6 | [RAG](04_Domain3_AI.md#5-rag) | 14 | 0 | 5 | ☐ | ☐ |
| 7 | [Full-text and hybrid](04_Domain3_AI.md#4-full-text-and-hybrid-search) | 9 | 0 | 5 | ☐ | ☐ |
| 8 | [Triggers and change data](03_Domain2_Secure_Optimize_Deploy.md#7-handling-data-changes-and-monitoring) | 5 | 5 | 4 | ☐ | ☐ |
| 9 | [Copilot and MCP](02_Domain1_Design_Develop.md#5-ai-assisted-tools-copilot-and-mcp) | 11 | 5 | 3 | ☐ | ☐ |
| 10 | [Views, functions](02_Domain1_Design_Develop.md#3-views-functions-procedures-triggers) | 10 | 2 | 3 | ☐ | ☐ |
| 11 | [Transactions and blocking](03_Domain2_Secure_Optimize_Deploy.md#3-transactions-blocking-deadlocks) | 6 | 2 | 3 | ☐ | ☐ |
| 12 | [Monitoring](03_Domain2_Secure_Optimize_Deploy.md#4-performance-and-tiers) | 6 | 0 | 3 | ☐ | ☐ |
| 13 | [Schema, constraints, sequences](02_Domain1_Design_Develop.md#1-tables-constraints-sequences-indexes-partitioning) | 7 | 2 | 3 | ☐ | ☐ |
| 14 | [Identity and secrets](03_Domain2_Secure_Optimize_Deploy.md#2-identity-and-secrets) | 4 | 1 | 3 | ☐ | ☐ |
| 15 | [Stored procedures](02_Domain1_Design_Develop.md#stored-procedure-with-error-handling) | 3 | 1 | 3 | ☐ | ☐ |
| 16 | [Git and pull requests](03_Domain2_Secure_Optimize_Deploy.md#git) | 5 | 2 | 2 | ☐ | ☐ |
| 17 | [External models](04_Domain3_AI.md#1-models-and-credentials) | 7 | 1 | 2 | ☐ | ☐ |
| 18 | [Embeddings](04_Domain3_AI.md#2-embeddings-and-chunking) | 5 | 1 | 2 | ☐ | ☐ |
| 19 | [Partitioning](02_Domain1_Design_Develop.md#partitioning) | 4 | 2 | 2 | ☐ | ☐ |
| 20 | [Temporal, ledger, memory, external](02_Domain1_Design_Develop.md#2-specialized-tables) | 2 | 1 | 2 | ☐ | ☐ |
| 21 | [Graph](02_Domain1_Design_Develop.md#2-specialized-tables) | 2 | 1 | 2 | ☐ | ☐ |
| 22 | [Indexes and columnstore](02_Domain1_Design_Develop.md#indexes) | 4 | 5 | 1 | ☐ | ☐ |
| 23 | [Service tiers](03_Domain2_Secure_Optimize_Deploy.md#4-performance-and-tiers) | 1 | 0 | 0 | ☐ | ☐ |

## About these notes

- Built from the [164-page notes PDF](../TOPICS/DP-800Notes260612.pdf), the three question files in [DUMPS](../DUMPS/), the domain notes one folder up and, for vector details, the Microsoft Learn copies.
- The question sources are third-party, so their answers are not verified Microsoft answers. Check "Verify" notes there.
- Code samples are short patterns for recall and were not run against a database.
- The PDF sits inside `TOPICS`. Move it out before you delete that folder.
