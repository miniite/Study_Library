---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/01_Caveats_for_vacuum"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Caveats for vacuum

[← overview](<_index.md>) · [Example syntax for vacuum →](<02_Example_syntax_for_vacuum.md>) · section 1/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The default retention threshold for data files after running `VACUUM` is 7 days. To change this behavior, see [Configure data retention for time travel queries](<../history/_index.md>).

`VACUUM` might leave behind empty directories after removing all files from within them. Subsequent `VACUUM` operations delete these empty directories.

Some table features, such as deletion vectors, use metadata files to mark data as deleted rather than rewriting data files. Use `REORG TABLE ... APPLY (PURGE)` to commit these deletions and rewrite data files. See [Purge metadata-only deletes to force data rewrite](#purge).

Important

- In Databricks Runtime 13.3 LTS and above, `VACUUM` semantics for shallow clones with Unity Catalog managed tables differ from other tables. See [Use `VACUUM` with Unity Catalog shallow clones](<../clone_unity_catalog/_index.md>).
- `VACUUM` removes all files from directories not managed by Azure Databricks, ignoring directories beginning with `_` or `.`. If you're storing additional metadata like Structured Streaming checkpoints within a table directory, use a directory name such as `_checkpoints`.
  - Data for change data feed is managed in the `_change_data` directory and removed with `VACUUM`. See [Use change data feed on Azure Databricks](<../change_data_feed/_index.md>).
  - Bloom filter indexes (deprecated) use the `_delta_index` directory. `VACUUM` cleans up files in this directory. See [Bloom filter indexes (deprecated)](<../bloom_filters.md>).
- The ability to query table versions older than the retention period is lost after running `VACUUM`.
- Log files are deleted automatically and asynchronously after checkpoint operations and are not governed by `VACUUM`. While the default retention period of log files is 30 days, running `VACUUM` on a table removes the data files necessary for time travel.
- When disk caching is enabled, a cluster might contain data from Parquet files that have been deleted with `VACUUM`. Therefore, it may be possible to query the data of previous table versions whose files have been deleted. Restarting the cluster will remove the cached data. See [Configure the disk cache](<../disk_cache.md#configure-cache>).
