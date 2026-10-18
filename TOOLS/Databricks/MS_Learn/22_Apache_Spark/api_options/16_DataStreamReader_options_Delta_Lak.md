---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/16_DataStreamReader_options_Delta_Lak"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options - Delta Lake

[← DataStreamReader options - Auto Loader](<15_DataStreamReader_options_Auto_Load.md>) · [DataStreamReader options - Kafka →](<17_DataStreamReader_options_Kafka.md>) · section 16/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading from a Delta Lake table using `spark.readStream`.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `allowSourceColumnDrop` | None | A version number or `always` | Set to a Delta table version number or `always` to allow the stream to continue after columns are dropped from the source table schema. When set to a version number, acknowledges all schema changes up to that version. Requires `schemaTrackingLocation`. See [Rename and drop columns with Delta Lake column mapping](<../../21_Tables/column_mapping.md>). |
| `allowSourceColumnRename` | None | A version number or `always` | Set to a Delta table version number or `always` to allow the stream to continue after columns are renamed in the source table. When set to a version number, acknowledges all schema changes up to that version. Requires `schemaTrackingLocation`. See [Rename and drop columns with Delta Lake column mapping](<../../21_Tables/column_mapping.md>). |
| `allowSourceColumnTypeChange` | None | A version number or `always` | Set to a Delta table version number or `always` to allow the stream to continue after column types are changed in the source table. When set to a version number, acknowledges all schema changes up to that version. Requires `schemaTrackingLocation`. See [Type widening](<../../21_Tables/type_widening/_index.md>). |
| `excludeRegex` | None | A Java regex string | A regular expression pattern. Files whose paths match the pattern are excluded from the streaming read. Useful for filtering out files that do not conform to the expected naming convention. |
| `failOnDataLoss` | `true` | `true`, `false` | Whether to fail the streaming query if source data has been deleted due to log retention (`logRetentionDuration`). Set to `false` to skip missing data and continue processing. See [Configure data retention for time travel queries](<../../21_Tables/history/_index.md>). |
| `ignoreChanges` (deprecated) | `false` | `true`, `false` | Available in Databricks Runtime 11.3 LTS and lower. Re-emits rewritten data files after modification operations such as `UPDATE`, `MERGE INTO`, `DELETE`, or `OVERWRITE`. Unchanged rows may be emitted alongside new rows, so downstream consumers must handle duplicates. Deletes are not propagated downstream. Replaced by `skipChangeCommits` in Databricks Runtime 12.2 LTS and above. |
| `ignoreDeletes` (deprecated) | `false` | `true`, `false` | Ignores transactions that delete data at partition boundaries (full partition drops only). Does not handle non-partition deletes, updates, or other modifications. Use `skipChangeCommits` instead. |
| `readChangeFeed` or `readChangeData` | `false` | `true`, `false` | Whether to enable reading the change data feed for the streaming query. When enabled, the stream emits row-level changes (inserts, updates, and deletes) with additional metadata columns. See [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>). |
| `schemaTrackingLocation` | None | A path string | Path to a directory where Delta Lake tracks schema changes for the streaming read. Required when streaming from tables with column mapping enabled and using `allowSourceColumn*` options to handle schema evolution. Must be within the `checkpointLocation` of the streaming query. See [Rename and drop columns with Delta Lake column mapping](<../../21_Tables/column_mapping.md>). |
| `skipChangeCommits` | `false` | `true`, `false` | Ignores transactions that delete or modify existing records and processes only appends. Databricks recommends this option for most workloads that do not use change data feeds. Available in Databricks Runtime 12.2 LTS and above. See [Skip upstream change commits with `skipChangeCommits`](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#skipChangeCommits). |
| `startingTimestamp` | Latest available | A timestamp string such as `2019-01-01T00:00:00.000Z` or a date string such as `2019-01-01` | Timestamp to start reading from. The stream reads all table changes committed at or after the specified timestamp. If the timestamp precedes all available table commits, the stream starts from the earliest available commit. Cannot be used together with `startingVersion`. Ignored if the streaming checkpoint already exists. |
| `startingVersion` | Latest available | A positive integer, `0`, or `latest` | Delta table version to start reading from. The stream reads all changes committed at or after the specified version. Specify `latest` to start from only the most recent changes. Cannot be used together with `startingTimestamp`. Ignored if the streaming checkpoint already exists. See [Work with table history](<../../21_Tables/history/_index.md>). |
| `withEventTimeOrder` | `false` | `true`, `false` | Divides the initial table snapshot into event time buckets to prevent records from being incorrectly marked as late events and dropped in stateful queries with watermarks. Cannot be changed after initial snapshot processing has begun without deleting the checkpoint. Available in Databricks Runtime 11.3 LTS and above. See [Process initial snapshot without dropping data](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#initial-snapshot). |
