---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_backfill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backfilling historical data with pipelines

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill)

<!-- explainer:start -->
> **From Microsoft Learn** - Backfill historical data into streaming tables in Lakeflow pipelines without disrupting ongoing processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In data engineering, *backfilling* refers to the process of retroactively processing historical data through a data pipeline that was designed for processing current or streaming data.

Typically, this is a separate flow sending data into your existing tables. The following illustration shows a backfill flow sending historical data to the bronze tables in your pipeline.

![Backfill flow adding historical data to an existing workflow](<../../_media/dlt_backfill_process_2b7bc4_583cd0.png>)

Some scenarios that might require a backfill:

- Process historical data from a legacy system to train a machine learning (ML) model or build a historical trend analysis dashboard.
- Reprocess a subset of data due to a data quality issue with upstream data sources.
- Your business requirements changed and you need to backfill data for a different time period that was not covered by the initial pipeline.
- Your business logic changed and you need to reprocess both historical and current data.

The backfill flow you use depends on the target table and source data. For an `AUTO CDC` slowly changing dimension (SCD) Type 1 target with an authoritative snapshot, use a one-time `AUTO CDC FROM SNAPSHOT` flow. For an SCD migration that replays historical changes, use a one-time `AUTO CDC` flow.

For append-only backfills: Use a specialized append flow with the `ONCE` option to backfill an append-only streaming table. See [append\_flow](<../ldp_python_ref_append_flow.md>) or [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>) for more information about the `ONCE` option.

## Sections (read in order)

1. [Considerations when backfilling historical data into a streaming table + Example: Add a backfill to an existing pipeline](<01_Considerations_when_backfilling_hi.md>)
2. [Add a backfill to an AUTO CDC SCD Type 1 table](<02_Add_a_backfill_to_an_AUTO_CDC_SCD.md>)
3. [Example: Backfill an SCD target during a migration](<03_Example_Backfill_an_SCD_target_dur.md>)
