---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/streaming/01_Requirements_Create_streaming_tabl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone streaming tables - Requirements + Create streaming tables

[← overview](<_index.md>) · [Refresh a streaming table →](<02_Refresh_a_streaming_table.md>) · section 1/5 of [Use standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Create, refresh, and monitor standalone streaming tables with `CREATE OR REFRESH STREAMING TABLE`, including Auto Loader ingestion and AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

For compute options, permissions, and other requirements for creating, refreshing, and querying standalone streaming tables, see [Requirements for standalone pipelines](<../compute.md>).

A streaming table is defined by a SQL query in Databricks SQL. When you create a streaming table, the data currently in the source tables is used to build the streaming table. After that, you refresh the table, usually on a schedule, to pull in any added data in the source tables to append to the streaming table.

When you create a streaming table, you are considered the owner of the table.

To create a streaming table from an existing table, use the [CREATE STREAMING TABLE statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table), as in the following example:

```sql
CREATE OR REFRESH STREAMING TABLE sales
  SCHEDULE EVERY 1 hour
  AS SELECT product, price FROM STREAM raw_data;
```

In this case, the streaming table `sales` is created from specific columns of the `raw_data` table, with a schedule to refresh every hour. The query used must be a *streaming* query. Use the `STREAM` keyword to use streaming semantics to read from the source.

### Compute used for refresh

When you create a streaming table using the `CREATE OR REFRESH STREAMING TABLE` statement, the initial data refresh and population begin immediately. These operations do not consume Databricks SQL warehouse compute. Instead, streaming tables rely on serverless pipelines for both creation and refresh. A dedicated serverless pipeline is automatically created and managed by the system for each streaming table.

### Load files with Auto Loader

To create a streaming table from files in a volume, you use Auto Loader. Use Auto Loader for most data ingestion tasks from cloud object storage. Auto Loader and pipelines are designed to incrementally and idempotently load ever-growing data as it arrives in cloud storage.

To use Auto Loader in Databricks SQL, use the `read_files` function. The following examples shows using Auto Loader to read a volume of JSON files into a streaming table:

```sql
CREATE OR REFRESH STREAMING TABLE sales
  SCHEDULE EVERY 1 hour
  AS SELECT * FROM STREAM read_files(
    "/Volumes/my_catalog/my_schema/my_volume/path/to/data",
    format => "json"
  );
```

To read data from cloud storage, you can also use Auto Loader:

```sql
CREATE OR REFRESH STREAMING TABLE sales
  SCHEDULE EVERY 1 hour
  AS SELECT *
  FROM STREAM read_files(
    'abfss://myContainer@myStorageAccount.dfs.core.windows.net/analysis/*/*/*.json',
    format => "json"
  );
```

To learn about Auto Loader, see [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/). To learn more about using Auto Loader in SQL, with examples, see [Load data from object storage](<../../07_Data_Engineering/sql_dev/_index.md>).

### Streaming ingestion from other sources

For example of ingestion from other sources, including Kafka, see [Load data in pipelines](<../../07_Data_Engineering/load/_index.md>).

### Apply change data capture (CDC) with Auto CDC flows

Use the `FLOW AUTO CDC` clause to process change data capture (CDC) records from a source into a streaming table. Previously, the `MERGE INTO` statement was commonly used for processing CDC records on Azure Databricks. However, `MERGE INTO` can produce incorrect results because of out-of-sequence records or requires complex logic to re-order records. See [Change data capture and snapshots](<../../07_Data_Engineering/what_is_cdc/_index.md>).

`AUTO CDC` simplifies CDC by automatically handling out-of-order records. You specify keys to identify records, a sequence column for ordering, and whether to store results as SCD type 1 (direct updates) or SCD type 2 (history tracking).

The following example creates a streaming table that applies CDC changes using SCD type 1:

```sql
CREATE OR REFRESH STREAMING TABLE target
  FLOW AUTO CDC
  FROM stream(cdc_data.users)
  KEYS (userId)
  SEQUENCE BY sequenceNum
  STORED AS SCD TYPE 1;
```

The following example uses SCD type 2 to retain a history of changes:

```sql
CREATE OR REFRESH STREAMING TABLE target
  FLOW AUTO CDC
  FROM stream(cdc_data.users)
  KEYS (userId)
  APPLY AS DELETE WHEN operation = "DELETE"
  SEQUENCE BY sequenceNum
  COLUMNS * EXCEPT (operation, sequenceNum)
  STORED AS SCD TYPE 2;
```

For full details on Auto CDC options and behavior, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<../../07_Data_Engineering/cdc/_index.md>). For the complete syntax reference, see [CREATE STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table).

### Apply selective batch replacement with REPLACE WHERE flows

Use the `FLOW REPLACE WHERE` clause to recompute and overwrite a targeted subset of a streaming table without reprocessing your entire table history. `REPLACE WHERE` flows are well-suited for incremental batch processing of joins and aggregations, late-arriving data, upstream reprocessing, schema evolution, and backfills.

For full details on `REPLACE WHERE` flows, including requirements, predicate overrides, and incremental refresh, see [REPLACE WHERE flows for standalone streaming tables](<../flows_replace_where/_index.md>).

### Apply partial snapshot replacement with REPLACE USING flows

Important

REPLACE USING flows are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use the `FLOW REPLACE USING` clause to keep a streaming table in sync with a stream of partial snapshots. On each update, a REPLACE USING flow replaces all rows that match the specified key columns and leaves all other rows unchanged. A `SEQUENCE BY` column orders the updates so the highest sequence for a key always wins, even when updates arrive out of order. For example:

```sql
CREATE OR REFRESH STREAMING TABLE payments_current
FLOW REPLACE USING (payment_id) SEQUENCE BY payment_date BY NAME
SELECT payment_id, booking_id, status, payment_date
FROM STREAM(samples.wanderbricks.payments);
```

`BY NAME` is required. It matches columns by name rather than position.

REPLACE USING behaves the same for standalone streaming tables as it does in Lakeflow pipelines. For how it works, sequencing, expectations, limitations, and examples, see [Partial snapshot replacement with REPLACE USING flows](<../../07_Data_Engineering/flows_replace_using/_index.md>). The following differences apply to standalone streaming tables:

- **Define the flow in SQL.** Author the REPLACE USING flow with the inline SQL `FLOW REPLACE USING` clause on `CREATE OR REFRESH STREAMING TABLE`. The standalone `CREATE FLOW` statement is a Lakeflow pipeline construct and isn't used for standalone streaming tables.
- **Compute is managed for you.** Standalone streaming tables run on system-managed serverless pipelines and require Databricks Runtime 18.2 and above. You don't choose between classic and serverless compute.

### Ingest new data only

By default, the `read_files` function reads all existing data in the source folder during table creation, and then processes newly arriving records with each refresh.

To avoid ingesting data that already exists in the source folder at the time of table creation, set the `includeExistingFiles` option to `false`. This means that only data that arrives in the folder after table creation is processed. For example:

```sql
CREATE OR REFRESH STREAMING TABLE sales
  SCHEDULE EVERY 1 hour
  AS SELECT *
  FROM STREAM read_files(
    '/path/to/files',
    includeExistingFiles => false
  );
```

### Runtime version

Streaming tables always run on the latest Databricks SQL runtime version. The `pipelines.channel` table property, previously used to select a `preview` or `current` runtime channel, is no longer supported and has no effect. If an existing definition includes this property, it is safely ignored and you do not need to remove it.

### Hide sensitive data

You can use streaming tables to hide sensitive data from users accessing the table. One approach is to define the query so that it excludes sensitive columns or rows entirely. Alternatively, you can apply column masks or row filters based on the permissions of the querying user. For example, you might hide the `tax_id` column for users who are not in the group `HumanResourcesDept`. To do this, use the `ROW FILTER` and `MASK` syntax during the creation of the streaming table. For more information, see [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).
