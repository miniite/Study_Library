---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history/04_Restore_a_table_to_an_earlier_stat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with table history - Restore a table to an earlier state

[← Time travel](<03_Time_travel.md>) · [Find the last commit version →](<05_Find_the_last_commit_version.md>) · section 4/5 of [Work with table history](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Audit every write to a Delta Lake or Apache Iceberg table with DESCRIBE HISTORY, query earlier versions with time travel, and restore a table to a past state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history](https://learn.microsoft.com/en-us/azure/databricks/tables/history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `RESTORE` command to restore a table to a previous version or timestamp, including for these scenarios:

- You can restore an already restored table.
- You can restore a [cloned](<../clone_2e9b9b/_index.md>) table.

Consider the following requirements:

- To restore a table, you must have `MODIFY` permission for the table.
- After data files are deleted, manually or by `VACUUM`, you can't restore a table to an older version that references those files. Restoring to this version partially is still possible if `spark.sql.files.ignoreMissingFiles` is set to `true`.
- To restore by timestamp, use the formats `yyyy-MM-dd HH:mm:ss` or `yyyy-MM-dd`.

```sql
RESTORE TABLE target_table TO VERSION AS OF <version>;
RESTORE TABLE target_table TO TIMESTAMP AS OF <timestamp>;
```

For syntax details, see [RESTORE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-restore).

### Streaming behavior

Restore is a data-changing operation and might result in duplicate data for downstream workloads. Log entries added by the `RESTORE` command contain [dataChange](https://github.com/delta-io/delta/blob/master/PROTOCOL.md#add-file-and-remove-file) set to true.

For downstream workloads, such as a [Structured streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) job that processes the updates to a table, the data change log entries added by the restore operation are considered new data updates, and processing them may result in duplicate data.

For example:

| Table version | Operation | Log updates | Records in data change log updates |
| --- | --- | --- | --- |
| 0 | `INSERT` | `AddFile(/path/to/file-1, dataChange = true)` | (name = Viktor, age = 29), (name = George, age = 55) |
| 1 | `INSERT` | `AddFile(/path/to/file-2, dataChange = true)` | (name = George, age = 39) |
| 2 | `OPTIMIZE` | `AddFile(/path/to/file-3, dataChange = false), RemoveFile(/path/to/file-1), RemoveFile(/path/to/file-2)` | No records. `OPTIMIZE` compaction does not change the data in the table. |
| 3 | `RESTORE(version=1)` | `RemoveFile(/path/to/file-3), AddFile(/path/to/file-1, dataChange = true), AddFile(/path/to/file-2, dataChange = true)` | (name = Viktor, age = 29), (name = George, age = 55), (name = George, age = 39) |

In the preceding example, the `RESTORE` command results in updates that were previously seen when reading the table version 0 and 1. If a streaming query reads this table again, then these files are considered as newly added data and are processed again.

### Restore metrics

After completing, `RESTORE` reports the following metrics as a single row DataFrame:

- `table_size_after_restore`: The size of the table after restoring.
- `num_of_files_after_restore`: The number of files in the table after restoring.
- `num_removed_files`: Number of files removed (logically deleted) from the table.
- `num_restored_files`: Number of files restored due to rolling back.
- `removed_files_size`: Total size in bytes of the files that are removed from the table.
- `restored_files_size`: Total size in bytes of the files that are restored.

  ![Restore metrics example](<../../_media/restore_metrics_b3fe3a_3300cb.png>)
