---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/full_refresh_st"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/full-refresh-st"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full refresh for streaming tables

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/full-refresh-st)

<!-- explainer:start -->
> **From Microsoft Learn** - A full refresh of a streaming table in Lakeflow pipelines truncates the table, clears checkpoints, and reprocesses all source data from the beginning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/full-refresh-st](https://learn.microsoft.com/en-us/azure/databricks/ldp/full-refresh-st); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A full refresh of a streaming table discards all existing data and metadata and restarts the stream from the beginning. Specifically, it truncates the streaming table, removes all checkpoint data, and restarts the streaming process with new checkpoints for every flow writing to the table. The following sections cover when to run a full refresh, its impact on data sources, and best practices.

For an overview of how refreshes work across pipeline datasets, see [How do pipelines refresh?](<refresh.md>). For guidance on how to trigger a full refresh, see [Run a pipeline update](<updates/_index.md>).

## Impact on data sources

A full refresh removes all existing data from the streaming table. If your data source has retention limits (such as Kafka topics with short retention periods), some historical data may become unrecoverable after a full refresh.

For example, if your source is Kafka with 24-hour retention and you run a full refresh after that window, older messages are no longer available and cannot be reprocessed.

Note

Full refreshes are not recommended for high-volume streaming workloads or when upstream retention prevents replaying historical data.

If the streaming table has dependent downstream tables, the pipeline fails until those tables are also fully refreshed, unless the streaming table has [skipChangeCommits](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#ignore-changes) enabled. Downstream materialized views must also be fully refreshed.

## When to run a full refresh

Full refreshes must be triggered explicitly. You can run a full refresh by clicking **Full Refresh** in the pipeline UI or by enabling auto full refresh in Lakeflow Connect.

A full refresh is recommended when changes prevent a streaming query from safely resuming from its existing checkpoint, or when previously processed data would become inconsistent with updated logic, schema, or source configuration. The following sections describe common scenarios.

### Schema changes

The following schema changes in the target table are not backward-compatible and require a full refresh:

- Renaming columns without column mapping mode enabled.
- Changing deduplication columns.
- Modifying column data types, including:
  - Type narrowing (for example, `BIGINT → INT` or `DOUBLE → FLOAT`).
  - Incompatible type changes (for example, `STRING → INT`).
- Hard deletion of columns from the table schema.

For these types of schema changes, Databricks recommends creating a new column with the desired schema or name, then using a view on top of the streaming table to union the old and new values.

### Physical data layout changes

The following physical data layout changes require a full refresh:

- Migrating from legacy partitioning to a new clustering scheme.

### Upstream source changes

The following upstream source changes require a full refresh:

- Modifying the source tables read by the streaming query.
- Switching between source types (for example, Kafka to Delta or Auto Loader to Kafka).
- Changing source locations, such as table paths or Kafka topic subscriptions.
- Dropping and recreating a source Delta table, even when the schema remains unchanged.

### Stateful processing changes

The following stateful processing changes require a full refresh:

- Modifying aggregation grouping keys or aggregate functions.
- Adding or removing aggregations.
- Changing join keys or join types.
- Adding or removing joins.
- Modifying deduplication columns or deduplication logic.

### Data continuity issues

A full refresh may be required when data continuity is compromised:

- CDC logs have become unavailable due to retention expiration.
- Corruption or deletion of the streaming checkpoint directory.
- Corruption or loss of schema tracking or schema location files.

For more information on recovering a pipeline from checkpoint failure, see [Recover a pipeline from streaming checkpoint failure](<recover_streaming/_index.md>).

## Limitations

The following limitations apply to full refreshes. See [Best practices](#best-practices) for information to help working within these limitations.

- A full refresh does not reprocess data unless your source retains the full historical dataset.
- Large datasets can make full refreshes costly and time-consuming.
- Downstream consumers that depend on the table may fail or return incomplete results until the refresh completes.

## Best practices

| Situation | Best practices |
| --- | --- |
| Design for stability | Plan your schema to avoid changes that require a full refresh. Adding columns is generally safe, while modifying existing columns or partitioning schemes typically requires recomputing the table. |
| Stream from sources with short retention periods | Streaming from sources, such as a Kafka topic, that do not have long retention periods means that a full refresh loses data not still in the source. To avoid losing historical data, stream raw data into a streaming table (a bronze table, in the [medallion architecture](<../17_Architecture/medallion/_index.md>)). Use flexible column types (variant or string, for example), to avoid this table requiring a full refresh if upstream data changes. This table can store historical data and be used by downstream streaming tables (that may have stricter types or other structural changes). If the downstream tables require a full refresh, this table has historical data, while not requiring a full refresh itself. |
| Consider alternatives before running a full refresh | Alternatives include:   - If changing the source of a flow, consider creating a new flow rather than updating the existing flow of a streaming table. This preserves the existing data in the table, but may write duplicate data because the new flow has a new checkpoint. - Alternatively, you can reset the checkpoint, but this may lead to duplicate data being written to the target table. - If none of these options is acceptable, consider creating a new streaming table and using a view to union the old and new streaming tables. |
| When a full refresh is required | Follow these best practices when a full refresh *is* required:   - Test the operation in a development or staging environment. - Document downstream dependencies that are affected. - Schedule the refresh during a maintenance window to minimize impact on production workloads. - Ensure the source system retains enough historical data to replay the stream. |

To backfill data after a full refresh, you can create an `append once` [flow](<flows_backfill/_index.md>). This performs a one-time backfill without continuing to run after the first backfill. The code remains in your pipeline, and if the pipeline is ever fully refreshed again, the backfill reruns.
