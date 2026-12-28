# DP-800 detailed notes

Longer explanations to read once you know the [short notes](../SHORT_NOTES/00_Tracker.md).

```
DETAILED_NOTES
├── Domain 1  01 Database objects
│             02 Programmability, T-SQL, AI tools
├── Domain 2  03 Security
│             04 Performance and concurrency
│             05 CI/CD, DAB, change handling, monitoring
├── Domain 3  06 Models and embeddings
│             07 Search and RAG
├── 08 Errors, scenario lookup, claims to distrust
└── 09 Index walkthrough (6 types, code, when to skip)
```

| File | Weight | Done |
|---|---|---|
| [01 Database objects](01_D1_Database_Objects.md) | 35-40 % (with 02) | ☐ |
| [02 Programmability and T-SQL](02_D1_Programmability_TSQL_AI_Tools.md) | | ☐ |
| [03 Security](03_D2_Security.md) | 35-40 % (with 04, 05) | ☐ |
| [04 Performance](04_D2_Performance_Transactions.md) | | ☐ |
| [05 CI/CD, DAB, monitoring](05_D2_CICD_DAB_Change_Monitoring.md) | | ☐ |
| [06 Models and embeddings](06_D3_Models_Embeddings.md) | 25-30 % (with 07) | ☐ |
| [07 Search and RAG](07_D3_Search_RAG.md) | | ☐ |
| [08 Reference](08_Reference_Errors_and_Cautions.md) | all | ☐ |
| [09 Index walkthrough](09_Index_Walkthrough.md) | Domains 1 and 3 | ☐ |

Sections in notes 01-07 and in short notes 02-04 carry a 📂 line pointing to the matching SQL / T-SQL notes in this library.

## How these were made

- Written in my own words. Coverage was compared mainly with [kengio/dp-800-study-guide](https://github.com/kengio/dp-800-study-guide) (MIT licence, © 2026 Suppaseth Charoenkarnka). [Kavi274/dp800-study-app](https://github.com/Kavi274/dp800-study-app) and [demonjd2026-afk](https://github.com/demonjd2026-afk/Microsoft-Certified-SQL-AI-Developer-Associate) were only skimmed by their headings.
- [Pran0406/DP800](https://github.com/Pran0406/DP800) holds commercial mock-exam and "dumps" PDFs. No questions were copied from it.
- A few points were checked against your local Microsoft Learn copies; most were not. Code samples have not been run against a database, except the setup and sections 1-3 of note 09.
