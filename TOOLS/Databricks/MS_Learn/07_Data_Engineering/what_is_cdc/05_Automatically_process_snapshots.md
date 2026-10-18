---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/05_Automatically_process_snapshots"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - Automatically process snapshots

[← Automatically process CDC feeds](<04_Automatically_process_CDC_feeds.md>) · [Additional CDC capabilities →](<06_Additional_CDC_capabilities.md>) · section 5/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When CDC feeds aren't available, Azure Databricks provides the `AUTO CDC FROM SNAPSHOT` API. This API is designed for snapshot-based ingestion; it compares *consecutive snapshots*, generates a synthetic change feed, and applies SCD Type 1 or Type 2 logic into the target table. The target table can provide a CDC feed (called a *change data feed* (CDF) in Delta tables) of either SCD Type 1 or Type 2 for downstream queries.

For code examples, see [AUTO CDC FROM SNAPSHOT examples](<../cdc/_index.md>).

`AUTO CDC FROM SNAPSHOT` is supported in the Python and SQL pipeline interfaces. Snapshots must be processed in ascending order by version. In both interfaces, each snapshot version after a successful commit must be greater than the previously committed version. A non-increasing version fails the update. Downstream processing, such as a materialized view that queries the output of an `AUTO CDC FROM SNAPSHOT` dataset, gets the benefits of CDC, including incremental processing and stable surrogate keys.

Note

`AUTO CDC FROM SNAPSHOT` is not just for initial loads. It is designed for ongoing processing when snapshots are your only available format. Each time a new snapshot arrives, the API compares it to the previous snapshot to derive changes and a change data feed.

For SCD Type 1 targets, you can combine `AUTO CDC FROM SNAPSHOT` with `AUTO CDC` when a source provides both periodic authoritative snapshots and a lower-latency CDC feed. See [Add a backfill to an AUTO CDC SCD Type 1 table](<../flows_backfill/_index.md>).

Use `AUTO CDC FROM SNAPSHOT` when:

- CDC is not enabled on the source database
- You only have access to periodic snapshots (full table dumps)
- You want the benefits of CDC for incremental processing, or to have a full history of changes.

`AUTO CDC FROM SNAPSHOT` handles the following automatically:

1. Compares consecutive snapshots to identify inserted, updated, and deleted records.
2. Generates a synthetic change feed based on the differences between snapshots.
3. Applies the same SCD logic as `AUTO CDC` to compute SCD Type 1 or Type 2.

Note

`AUTO CDC FROM SNAPSHOT` only knows about changes from one snapshot to the next, and does not get interim changes. For example, if you get daily snapshots, and a user changes their address twice in one day (from `A` to `B`, then from `B` to `C`), your change feed might go directly from `A` to `C`, because you only received snapshots for those times.

### Snapshot processing patterns

In Python, `AUTO CDC FROM SNAPSHOT` supports two patterns for determining snapshot versions.

**Snapshot processing using pipeline ingestion time**

The snapshot is read at the time of the pipeline run, and the ingestion time is used as the snapshot version. A new snapshot is ingested with each pipeline update. When a pipeline runs in continuous mode, multiple snapshots are ingested based on the trigger interval setting for the flow.

Use this pattern when snapshots arrive regularly and in order and you can rely on the pipeline run timestamp for versioning.

**Snapshot processing using version functions**

You provide a Python function that specifies which snapshot version to process at the time of the pipeline run. The function returns a tuple: `(DataFrame, version_number)`. The API processes snapshots in the order defined by version numbers. If the function returns a version that is not greater than the last successfully committed version, the update fails.

Use this pattern when:

- Multiple snapshots can arrive at the same time and need sequential processing.
- Snapshots can arrive out of order.
- You need explicit control over snapshot ordering.

**Snapshot processing in SQL**

In SQL, use the required `FROM SNAPSHOT` query to read snapshot data. To process ordered snapshots across pipeline updates, add a `WITH VERSION` query that selects the next version. A single update processes available versions until the version query returns no rows. Each version returned after a successful commit must be greater than the previously committed version.

A SQL snapshot flow without `WITH VERSION` supports only an initial load while the target is empty. For syntax and examples, see [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>).
