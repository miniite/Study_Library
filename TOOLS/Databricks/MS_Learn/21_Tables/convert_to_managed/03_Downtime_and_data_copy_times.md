---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/03_Downtime_and_data_copy_times"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Downtime and data copy times

[← Prerequisites](<02_Prerequisites.md>) · [Convert to a managed table →](<04_Convert_to_a_managed_table.md>) · section 3/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `SET MANAGED` command minimizes or eliminates downtime compared to alternative approaches, such as [`DEEP CLONE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-clone).

### External tables

The conversion process for external tables uses a two-step approach:

1. **Initial data copy (no downtime)**: The command copies table data and Delta transaction log from the external location to the managed location. Active readers and writers to the external table run without interruption.
2. **Switch to managed location (brief downtime)**: Commits made to the external location during the first step are moved to the managed location, and the table metadata is updated to register the new managed location. During this step, all writes to the external location are temporarily blocked, resulting in writer downtime. Readers on Databricks Runtime 16.4 LTS or above experience no downtime, but readers on Databricks Runtime 15.4 LTS and below might experience downtime.

The following table shows estimated downtime based on the size of the source table and an estimated throughput rate of 0.5-2 GB/CPU core/minute:

| Table size | Recommended cluster size | Estimated data copy time | Estimated reader and writer downtime |
| --- | --- | --- | --- |
| 100 GB or less | 32-core / X-Large SQL warehouse | ~6 min or less | ~1-2 min or less |
| 1 TB | 64-core / 2X-Large SQL warehouse | ~30 min | ~1-2 min |
| 10 TB | 256-core / 4X-Large SQL warehouse | ~1.5 hrs | ~1-5 min |

Note

Downtime might vary based on factors such as file size, number of files, and number of commits.

### Foreign tables

Foreign table conversion downtime depends on whether you use `MOVE` or `COPY`:

- For `MOVE`, downtime might occur as described for external tables. See [External tables](#ext-downtime).
- For `COPY`, you are responsible for managing downtime because the conversion process copies the source table to the managed storage location, creating two separate copies of the data. You are responsible for disabling reads and writes to the source table in the external catalog, and migrating workloads to use the new managed table.
