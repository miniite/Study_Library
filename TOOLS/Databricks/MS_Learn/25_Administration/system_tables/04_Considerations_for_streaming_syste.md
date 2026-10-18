---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables/04_Considerations_for_streaming_syste"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System tables reference - Considerations for streaming system tables

[← Configure system table data retention](<03_Configure_system_table_data_retent.md>) · [Known issues →](<05_Known_issues.md>) · section 4/5 of [System tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about Azure Databricks system tables for monitoring costs, auditing activity, tracking compute, and observing data and AI workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks uses OpenSharing to share system table data with customers. Be aware of the following considerations when streaming with OpenSharing:

- To stream from system tables, you must use Databricks Runtime 16.4 and above. To stream the change data feed (CDF) using the `readChangeFeed` option, you must use Databricks Runtime 17.3 and above.
- If you are using streaming with system tables, set the `skipChangeCommits` option to `true`. This ensures the streaming job is not disrupted by deletes in the system tables. See [Handle changes to source Delta Lake tables](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#ignore-changes).
- `Trigger.AvailableNow` is supported on Databricks Runtime 18.0 and above. The query captures the system table's current version when it starts, processes all available data in one or more micro-batches, and then stops. On Databricks Runtime 17.3 and below, `Trigger.AvailableNow` is converted to `Trigger.Once`, which processes a single micro-batch per run.
- System tables use the default 7 days retention for `VACUUM` (see [Configure data retention for time travel queries](<../../21_Tables/history/_index.md>)), meaning your streaming query might break if it lags behind by more than 7 days. Monitor your streams to make sure they catch up with the latest system table version.

If your streaming job isn't catching up to the latest system table version, use `Trigger.AvailableNow` (supported on Databricks Runtime 18.0 and above) so that each run processes the full available backlog, or increase the scheduled frequency of the job.

### Read incremental changes from streaming system tables

```python
spark.readStream.option("skipChangeCommits", "true").table("system.billing.usage")
```
