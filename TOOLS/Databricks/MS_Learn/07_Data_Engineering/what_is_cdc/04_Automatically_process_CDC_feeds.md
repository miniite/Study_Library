---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/04_Automatically_process_CDC_feeds"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - Automatically process CDC feeds

[← What is a snapshot?](<03_What_is_a_snapshot.md>) · [Automatically process snapshots →](<05_Automatically_process_snapshots.md>) · section 4/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks simplifies CDC processing through the `AUTO CDC` API within Lakeflow pipelines. This API is designed to process changes from CDC feeds on source databases or Delta tables with Change Data Feed enabled.

For SQL and Python code examples, see [AUTO CDC examples](<../cdc/_index.md>).

Use `AUTO CDC` when any of these is true:

- Your source system generates a Change Data Feed (CDF)
- You're reading from a Delta table with Change Data Feed enabled
- You have a CDC feed from a relational database (via tools such as Debezium or Oracle GoldenGate)

`AUTO CDC` automatically handles out-of-sequence records by processing events in the order defined by the sequencing column. The sequencing column must be a monotonically increasing representation of the correct event order, with one distinct update per key at each sequencing value. `NULL` sequencing values are not supported. For SCD Type 2, the pipeline propagates sequencing values to the `__START_AT` and `__END_AT` columns of the target table.

**Initial hydration:** When replicating an existing operational database table into Azure Databricks, you first need to load all historical data before processing ongoing changes. `AUTO CDC` supports this through *once flows*, a mode that processes all available data one time and then stops. After the initial load completes, use a triggered or continuous mode flow for ongoing CDC processing. This ensures consistent logic for both bulk and incremental loads.
