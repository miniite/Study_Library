---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc)

<!-- explainer:start -->
> **From Microsoft Learn** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines simplify change data capture (CDC) with the `AUTO CDC` and `AUTO CDC FROM SNAPSHOT` APIs. These APIs automate the complexity of computing slowly changing dimensions (SCD) Type 1 and Type 2 from either a CDC feed or database snapshots. The `AUTO CDC` API also supports bitemporal tracking, which records changes across two time dimensions (Beta). To learn more about SCD Type 1 and Type 2, see [Change data capture and snapshots](<../what_is_cdc/_index.md>). For more about bitemporal tracking, see [Bitemporal AUTO CDC](<../cdc_advanced/_index.md>).

Note

The `AUTO CDC` APIs replace the `APPLY CHANGES` APIs and have the same syntax. The `APPLY CHANGES` APIs are still available, but Databricks recommends using the `AUTO CDC` APIs in their place.

The API you use depends on the source of your change data:

- **`AUTO CDC`**: Use this when the source database has a CDC feed enabled. `AUTO CDC` processes changes from a change data feed (CDF). It is supported in both the pipeline SQL and Python interfaces.
- **`AUTO CDC FROM SNAPSHOT`**: Use this when CDC is not enabled on the source database and only snapshots are available. This API compares snapshots to determine changes and then processes them. It is supported in both the pipeline SQL and Python interfaces.

For SCD Type 1 targets, you can also combine an `AUTO CDC FROM SNAPSHOT` flow with one or more `AUTO CDC` flows. Use this pattern when a source provides periodic authoritative snapshots and a lower-latency CDC feed between snapshots.

Both APIs support updating tables using SCD Type 1 and Type 2:

- Use SCD Type 1 to update records directly. History is not retained for updated records.
- Use SCD Type 2 to retain a history of records, either on all updates or on updates to a specified set of columns.

For `AUTO CDC` only, you can also use bitemporal storage, which extends SCD Type 2 history to track changes across two time dimensions: business time and system time. Bitemporal is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Bitemporal AUTO CDC](<../cdc_advanced/_index.md>).

`AUTO CDC` also supports partial updates, where a change record updates only a subset of columns. See [Apply partial updates](<../cdc_advanced/_index.md>).

The `AUTO CDC` APIs are not supported by Apache Spark Declarative Pipelines.

For syntax and other references, see [AUTO CDC INTO (pipelines)](<../ldp_sql_ref_apply_changes_into/_index.md>), [create\_auto\_cdc\_flow](<../ldp_python_ref_apply_changes/_index.md>), and [create\_auto\_cdc\_from\_snapshot\_flow](<../ldp_python_ref_apply_changes_from_snapshot.md>).

Note

Use these APIs to update tables in your pipelines based on changes in source data. To learn how to record and query row-level change information for Delta tables, see [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>).

## Sections (read in order)

1. [Requirements + How AUTO CDC works](<01_Requirements_How_AUTO_CDC_works.md>)
2. [How AUTO CDC FROM SNAPSHOT works](<02_How_AUTO_CDC_FROM_SNAPSHOT_works.md>)
3. [Combine AUTO CDC FROM SNAPSHOT and AUTO CDC](<03_Combine_AUTO_CDC_FROM_SNAPSHOT_and.md>)
4. [AUTO CDC examples](<04_AUTO_CDC_examples.md>)
5. [AUTO CDC FROM SNAPSHOT examples](<05_AUTO_CDC_FROM_SNAPSHOT_examples.md>)
6. [Limitations](<06_Limitations.md>)
7. [Additional resources](<07_Additional_resources.md>)
