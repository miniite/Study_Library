---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/07_Recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - Recommendations

[← Additional CDC capabilities](<06_Additional_CDC_capabilities.md>) · [overview ↑](<_index.md>) · section 7/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use change data capture (CDC) when you want to only work with the changes to your data, for example, to allow downstream materialized views to be incrementally updated. Also use CDC when you want to maintain a history of the changes to your data, for example, to know who had what role at a specific point in time.

Use the AUTO CDC APIs when you need to replicate upstream data into Azure Databricks and keep it in sync with source changes. The right API depends on how your source system exposes changes:

- **Use `AUTO CDC`** when your source emits a change feed, for example, a relational database with CDC enabled (via tools such as Debezium or Oracle GoldenGate), a Delta table with Change Data Feed enabled, or any source that produces a stream of inserts, updates, and deletes with a sequencing column.
- **Use `AUTO CDC FROM SNAPSHOT`** when your source does not support CDC and only provides periodic full table dumps. This API infers changes by comparing consecutive snapshots and generates a synthetic change feed, so you get the same SCD processing benefits even without a native CDC feed.
- **Combine `AUTO CDC FROM SNAPSHOT` and `AUTO CDC`** for an SCD Type 1 target when periodic snapshots provide the authoritative state and a CDC feed provides lower-latency changes between snapshots.

In both cases, choose SCD Type 1 if you only need the current state of each record, or SCD Type 2 if you need to preserve a full history of changes for auditing, point-in-time reporting, or trend analysis.

## Additional resources

- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>): Learn how to implement CDC with the `AUTO CDC` and `AUTO CDC FROM SNAPSHOT` APIs.
- [Advanced AUTO CDC topics](<../cdc_advanced/_index.md>): Learn about advanced CDC topics, such as using DML operations, reading change data feeds, and monitoring metrics.
