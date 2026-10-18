---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced/03_Read_a_change_data_feed_from_a_mat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics - Read a change data feed from a materialized view

[← Read a change data feed from an AUTO CDC target table](<02_Read_a_change_data_feed_from_an_AU.md>) · [Apply partial updates →](<04_Apply_partial_updates.md>) · section 3/6 of [Advanced AUTO CDC topics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can read a change data feed from a materialized view created in a Lakeflow pipeline or in Databricks SQL. Use this to replicate materialized view changes to destinations outside Azure Databricks, or to keep a history of materialized view changes for auditing and reporting.

Materialized views use automatic change data feed, so you do not turn on the change data feed itself. Instead, you enable the change data feed on each materialized view that you need it on by meeting the following requirements. See [Automatic change data feed](<../../21_Tables/change_data_feed/_index.md>).

- To read the change data feed, you must use Databricks Runtime 18 LTS or above, on classic compute, serverless compute, or Databricks SQL.
- The materialized view, the pipeline that creates it, or the pipeline that reads it must use the `PREVIEW` channel.
- The materialized view must have row tracking enabled. Materialized views on serverless compute have row tracking enabled by default. See [Row tracking in Azure Databricks](<../../21_Tables/row_tracking.md>). To check whether row tracking is enabled on a materialized view, run:

  ```sql
  SHOW TBLPROPERTIES my_mv ('delta.enableRowTracking');
  ```
- To read the change data feed from a materialized view, enable the external metadata flag on the pipeline or the materialized view. For instructions, see [How to enable access for a dataset](<../../06_Data_guides/external_for_pipelines/_index.md>).

You read the change data feed from a materialized view the same way as from other Delta tables, using the `table_changes()` function, a streaming read, or the `readChangeFeed` option. For syntax and examples in SQL and Python, see [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>).

You can read a materialized view change data feed from inside a Databricks SQL materialized view or streaming table:

```sql
CREATE OR REFRESH STREAMING TABLE sales
  AS SELECT * FROM STREAM my_mv WITH (readChangeFeed=true)
```

### Limitations

In addition to the [automatic change data feed limitations](<../../21_Tables/change_data_feed/03_Limitations.md#limitations>), the following apply when you read a change data feed from a materialized view:

- The change data feed includes unchanged rows when the materialized view is fully rewritten, and it does not consolidate multiple updates to the same row into a single event. To filter these out, aggregate the change data feed by grouping on all columns to find inserts and deletes that share the same row values.
- Only Azure Databricks can query the change data feed for a materialized view. External Delta Lake and Iceberg clients cannot.
- Within Lakeflow pipelines, you can read a materialized view change data feed only from a different pipeline, and that pipeline must use the `PREVIEW` channel. Reading the change data feed of a materialized view in the same pipeline that creates it is not supported.
- You cannot create a vector search index from a materialized view.

## Get data about records processed by a CDC query in pipelines

Note

The following metrics are captured only by `AUTO CDC` queries and not by `AUTO CDC FROM SNAPSHOT` queries.

The following metrics are captured by `AUTO CDC` queries:

- **`num_upserted_rows`**: The number of output rows upserted into the dataset during an update.
- **`num_deleted_rows`**: The number of existing output rows deleted from the dataset during an update.

The `num_output_rows` metric, output for non-CDC flows, is not captured for `AUTO CDC` queries.
