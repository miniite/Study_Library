---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/07_Determine_the_refresh_type_of_an_u"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Determine the refresh type of an update

[← Incrementalization insights](<06_Incrementalization_insights.md>) · [Refresh policy →](<08_Refresh_policy.md>) · section 7/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To optimize the performance of materialized view refreshes, Azure Databricks uses a cost model to select the technique used for the refresh. The following table describes these techniques:

| Technique | Incremental refresh? | Description |
| --- | --- | --- |
| `FULL_RECOMPUTE` | No | The materialized view was fully recomputed |
| `NO_OP` | Not applicable | The materialized view was not updated because no changes to the base table were detected. |
| Any of:   - `ROW_BASED` - `PARTITION_OVERWRITE` - `WINDOW_FUNCTION` - `APPEND_ONLY` - `GROUP_AGGREGATE` - `GENERIC_AGGREGATE` | Yes | The materialized view was incrementally refreshed using the specified technique. |

See also [Refresh policy](#refresh-policy).

To determine the technique used, query the Lakeflow pipeline event log where the `event_type` is `planning_information`:

```sql
SELECT
  timestamp,
  message
FROM
  event_log(TABLE(<fully-qualified-table-name>))
WHERE
  event_type = 'planning_information'
ORDER BY
  timestamp desc;
```

Replace `<fully-qualified-table-name>` with the fully qualified name of the materialized view, including the catalog and schema.

Sample output for this command:

| timestamp | message |
| --- | --- |
| `2025-03-21T22:23:16.497+00:00` | `Flow 'sales' has been planned to be executed as ROW_BASED.` |

See [Pipeline event log](<../monitor_event_logs/_index.md>).
