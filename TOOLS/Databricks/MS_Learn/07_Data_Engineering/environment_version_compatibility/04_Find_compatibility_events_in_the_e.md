---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_version_compatibility/04_Find_compatibility_events_in_the_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Environment version compatibility - Find compatibility events in the event log

[← Compatibility events reference](<03_Compatibility_events_reference.md>) · [overview ↑](<_index.md>) · section 4/4 of [Environment version compatibility](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Limitations, behavior changes, compatibility scan, and event reference for environment versions on Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following query returns all compatibility events for a pipeline, ordered most recent first:

```sql
SELECT
  timestamp,
  message,
  details:behavior_change_in_spark_connect:issue AS issue
FROM event_log(<pipeline-id>)
WHERE event_type = 'behavior_change_in_spark_connect'
  AND level = 'WARN'
ORDER BY timestamp DESC;
```

To count events by issue code across recent updates:

```sql
SELECT
  details:behavior_change_in_spark_connect:issue AS issue,
  COUNT(*) AS occurrences
FROM event_log(<pipeline-id>)
WHERE event_type = 'behavior_change_in_spark_connect'
  AND level = 'WARN'
GROUP BY 1
ORDER BY occurrences DESC;
```

For how to query the event log, see [Query the event log](<../monitor_event_logs/_index.md>).

## Additional resources

- [Configure environment versions for pipelines](<../environment_versions.md>): feature overview, automatic migration, and how to enable an environment version yourself.
- [Pipeline event log schema](<../monitor_event_log_schema/_index.md>): full pipeline event log schema.
- [Pipeline event log](<../monitor_event_logs/_index.md>): how to query the pipeline event log.
