---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/01_Benefits_of_CDC_How_changes_are_ap"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - Benefits of CDC + How changes are applied: Current state or full history of changes

[← overview](<_index.md>) · [What is a CDC feed? →](<02_What_is_a_CDC_feed.md>) · section 1/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Benefits of CDC

Change data capture provides several benefits in your workloads.

- Change data is typically smaller than the full dataset, and changes can be processed by downstream queries as incremental updates to the data.
- Change data can be stored in a way that allows you to reconstruct records as they were at a specific time, giving you a full history for auditing, point-in-time reporting, or trend analysis.
- Change data allows for stable surrogate keys over time.

Slowly Changing Dimensions (SCD) define how upstream changes are applied and modeled after they land in analytical tables. Organizations might use different approaches based on their data needs. SCD Type 1 allows you to save only the current state of the dataset. SCD Type 2 saves the complete history of changes to the dataset. This section describes these in more detail.

### SCD Type 1: Current state only

SCD Type 1 overwrites old data with new data whenever changes occur, keeping only the latest version of each record. History is not retained.

Use SCD Type 1 when:

- You only need the current state of the data.
- You want downstream materialized views to incrementally refresh rather than fully recompute.
- You need stable surrogate keys for joins.

Only the latest version of the data is available in SCD1. It's a straightforward approach that you can think of as storing only the final table. If a record changes from `Owner` to `Manager,` only `Manager` remains in the table:

![Change data capture SCD Type 1 overview.](<../../_media/dlt_cdc_scd_type1_keep_latest_c094b6_b6dc84.png>)

### SCD Type 2: Historical tracking

SCD Type 2 maintains a complete historical record by creating multiple versions of data over time, each timestamped with metadata. The `__START_AT` and `__END_AT` columns define the validity period for each version of a record. Active records have `__END_AT = NULL`. You can view the state of the dataset as it was at any point in time.

Use SCD Type 2 when:

- Auditability or regulatory requirements demand historical tracking.
- Customer analytics requires understanding how entities evolved over time.
- Business logic requires point-in-time reporting.
- You need to analyze trends or compare historical states.

SCD Type 2 processing maintains a historical record of data changes. For example, if a record currently has the role field set to `Manager`, you can also see that the role was previously set to `Owner`. In the following image, that is exactly what happened to the record for `Chris`. You can tell the current record because it has a `null` value for the `end_at` field:

![Change data capture SCD Type 2 overview.](<../../_media/dlt_cdc_scd_type2_keep_all_c5604c_131e62.png>)
