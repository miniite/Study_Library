---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with table history

**Learn page, split into 5 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/history)

<!-- explainer:start -->
> **From Microsoft Learn** - Audit every write to a Delta Lake or Apache Iceberg table with DESCRIBE HISTORY, query earlier versions with time travel, and restore a table to a past state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history](https://learn.microsoft.com/en-us/azure/databricks/tables/history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For Apache Iceberg and Delta Lake tables, each operation that modifies a table creates a new table version. Use history information to audit operations, roll back a table, or query a table at a specific point in time using time travel.

Note

Don't use table history as a long-term backup solution for data archival. Use only the past 7 days for time travel operations unless you have set both data and log retention configurations to a larger value.

## Sections (read in order)

1. [Retrieve table history](<01_Retrieve_table_history.md>)
2. [Identify the type of `OPTIMIZE` operation](<02_Identify_the_type_of_OPTIMIZE_oper.md>)
3. [Time travel](<03_Time_travel.md>)
4. [Restore a table to an earlier state](<04_Restore_a_table_to_an_earlier_stat.md>)
5. [Find the last commit version](<05_Find_the_last_commit_version.md>)
