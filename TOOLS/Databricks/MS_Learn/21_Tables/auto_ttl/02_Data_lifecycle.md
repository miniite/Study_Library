---
id: "TOOLS/Databricks/MS_Learn/21_Tables/auto_ttl/02_Data_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic row deletion with auto time-to-live - Data lifecycle

[← Requirements + Turn on auto time-to-live](<01_Requirements_Turn_on_auto_time_to.md>) · [Monitor auto time-to-live →](<03_Monitor_auto_time_to_live.md>) · section 2/4 of [Automatic row deletion with auto time-to-live](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use auto time-to-live to automatically delete rows from Unity Catalog managed tables after a configurable time period.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Auto time-to-live can help automate data lifecycle management for tables with time-based retention requirements.

Auto time-to-live has a multi-stage data lifecycle. After a row has expired, predictive optimization asynchronously runs `DELETE` and `VACUUM` commands. If deletion vectors are enabled on the table, predictive optimization also runs `PURGE` before `VACUUM` to rewrite data files and remove deleted rows. See [Purge metadata-only deletes to force data rewrite](<../vacuum/04_Purge_metadata_only_deletes_to_for.md#purge-metadata-only-deletes-to-force-data-rewrite>).

Exact deletion timing is not guaranteed and may vary based on system load. For information on how to verify that data has been deleted, see [System tables](#system-tbls).

To configure auto time-to-live correctly for your data retention requirements, review the stages below:

| Stage | Duration | Description |
| --- | --- | --- |
| Expiration period | User defines when turning on auto time-to-live. | The number of days after the time column value when a row becomes eligible for deletion. Set this when you turn on auto time-to-live. |
| Buffer time | Up to 3 days per command (`DELETE`, `VACUUM`) | The delay between when rows become eligible for deletion and when predictive optimization deletes them. Delays can occur between row expiration and each asynchronous command, `DELETE` and `VACUUM`. Each delay is typically fewer than 3 days, up to a total of 6 days. |
| Data retention duration | User defines with a table property. | The length of time that deleted rows remain in storage and accessible by time travel. For Delta Lake tables, configure with `delta.deletedFileRetentionDuration`. For Apache Iceberg tables, configure with `iceberg.deletedFileRetentionDuration`. If the property is not set, the default is 7 days. See [Configure data retention for time travel queries](<../history/_index.md>). |

After permanent deletion via `VACUUM`, deleted rows are no longer accessible through time travel. See [Remove unused data files with vacuum](<../vacuum/_index.md>).

Here is a visual timeline of the data lifecycle, where a row with a time column value of `t` moves through four phases before its files are physically removed by `VACUUM`:

![Diagram of the auto time-to-live data lifecycle, showing expiration period, buffer time, data retention period, and permanent deletion phases along a day timeline.](<../../_media/auto_ttl_lifecycle_8f0b55_c26b17.svg>)

### Calculate configuration values for a target expiration period

Important

Auto time-to-live deletes data asynchronously. See [Data lifecycle](#lifecycle).

To set up predictive optimization to remove rows from storage within a target number of days, subtract the maximum buffer time (6 days) and the deleted file retention duration from your target:

```text
target_expiration_days = target_days - 6 - deletedFileRetentionDuration
```

For example, to remove rows within 30 days with the default 7-day retention period, set `expiration_days` to `17 DAYS`:

```text
target_expiration_days = 30 - 6 - 7 = 17 days
```

To remove rows within 90 days with a 30-day retention period, set `expiration_days` to `54 DAYS`:

```text
target_expiration_days = 90 - 6 - 30 = 54 days
```
