---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history_schema/03_Operation_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table history schema and operation metrics - Operation metrics

[← Understanding `partitionBy` in operation parameters](<02_Understanding_partitionBy_in_opera.md>) · [overview ↑](<_index.md>) · section 3/3 of [Table history schema and operation metrics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Look up the columns DESCRIBE HISTORY returns for Delta Lake and Apache Iceberg tables, plus the operationParameters and operationMetrics values per operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema](https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `history` operation returns a collection of operation metrics in the `operationMetrics` column map.

The following tables list the map key definitions by operation.

### `WRITE`, `CREATE TABLE AS SELECT`, `REPLACE TABLE AS SELECT`, `COPY INTO`

The following metrics are available for these operations:

| Metric name | Description |
| --- | --- |
| `numFiles` | The number of files written. |
| `numOutputBytes` | The size in bytes of the written contents. |
| `numOutputRows` | The number of rows written. |

### `STREAMING UPDATE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numAddedFiles` | The number of files added. |
| `numRemovedFiles` | The number of files removed. |
| `numOutputRows` | The number of rows written. |
| `numOutputBytes` | The size of the write in bytes. |

### `DELETE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numAddedFiles` | The number of files added. Not provided when partitions of the table are deleted. |
| `numRemovedFiles` | The number of files removed. |
| `numDeletedRows` | The number of rows removed. Not provided when partitions of the table are deleted. |
| `numCopiedRows` | The number of rows copied in the process of deleting files. |
| `executionTimeMs` | The time taken to execute the entire operation. |
| `scanTimeMs` | The time taken to scan the files for matches. |
| `rewriteTimeMs` | The time taken to rewrite the matched files. |

### `TRUNCATE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numRemovedFiles` | The number of files removed. |
| `executionTimeMs` | The time taken to execute the entire operation. |

### `MERGE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numSourceRows` | The number of rows in the source DataFrame. |
| `numTargetRowsInserted` | The number of rows inserted into the target table. |
| `numTargetRowsUpdated` | The number of rows updated in the target table. |
| `numTargetRowsDeleted` | The number of rows deleted in the target table. |
| `numTargetRowsCopied` | The number of target rows copied. |
| `numOutputRows` | The total number of rows written out. |
| `numTargetFilesAdded` | The number of files added to the sink (target). |
| `numTargetFilesRemoved` | The number of files removed from the sink (target). |
| `executionTimeMs` | The time taken to execute the entire operation. |
| `scanTimeMs` | The time taken to scan the files for matches. |
| `rewriteTimeMs` | The time taken to rewrite the matched files. |

### `UPDATE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numAddedFiles` | The number of files added. |
| `numRemovedFiles` | The number of files removed. |
| `numUpdatedRows` | The number of rows updated. |
| `numCopiedRows` | The number of rows just copied over in the process of updating files. |
| `executionTimeMs` | The time taken to execute the entire operation. |
| `scanTimeMs` | The time taken to scan the files for matches. |
| `rewriteTimeMs` | The time taken to rewrite the matched files. |

### `FSCK`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numRemovedFiles` | The number of files removed. |

### `CONVERT`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numConvertedFiles` | The number of Parquet files that have been converted. |

### `OPTIMIZE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numAddedFiles` | The number of files added. |
| `numRemovedFiles` | The number of files optimized. |
| `numAddedBytes` | The number of bytes added after the table was optimized. |
| `numRemovedBytes` | The number of bytes removed. |
| `minFileSize` | The size of the smallest file after the table was optimized. |
| `p25FileSize` | The size of the 25th percentile file after the table was optimized. |
| `p50FileSize` | The median file size after the table was optimized. |
| `p75FileSize` | The size of the 75th percentile file after the table was optimized. |
| `maxFileSize` | The size of the largest file after the table was optimized. |

### `CLONE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `sourceTableSize` | The size in bytes of the source table at the version that's cloned. |
| `sourceNumOfFiles` | The number of files in the source table at the version that's cloned. |
| `numRemovedFiles` | The number of files removed from the target table if a previous table was replaced. |
| `removedFilesSize` | The total size in bytes of the files removed from the target table if a previous table was replaced. |
| `numCopiedFiles` | The number of files that were copied over to the new location. 0 for shallow clones. |
| `copiedFilesSize` | The total size in bytes of the files that were copied over to the new location. 0 for shallow clones. |

### `RESTORE`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `tableSizeAfterRestore` | The table size in bytes after restore. |
| `numOfFilesAfterRestore` | The number of files in the table after restore. |
| `numRemovedFiles` | The number of files removed by the restore operation. |
| `numRestoredFiles` | The number of files that were added as a result of the restore. |
| `removedFilesSize` | The size in bytes of files removed by the restore. |
| `restoredFilesSize` | The size in bytes of files added by the restore. |

### `VACUUM`

The following metrics are available for this operation:

| Metric name | Description |
| --- | --- |
| `numDeletedFiles` | The number of deleted files. |
| `numVacuumedDirectories` | The number of vacuumed directories. |
| `numFilesToDelete` | The number of files to delete. |
