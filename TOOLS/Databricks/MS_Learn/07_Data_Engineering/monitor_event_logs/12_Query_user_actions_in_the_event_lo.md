---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/12_Query_user_actions_in_the_event_lo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Query user actions in the event log

[← Audit pipelines](<11_Audit_pipelines.md>) · [overview ↑](<_index.md>) · section 12/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the event log to audit events, for example, user actions. Events containing information about user actions have the event type `user_action`.

Information about the action is stored in the `user_action` object in the `details` field. Use the following query to construct an audit log of user events. This assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

```sql
SELECT timestamp, details:user_action:action, details:user_action:user_name FROM event_log_raw WHERE event_type = 'user_action'
```

| `timestamp` | `action` | `user_name` |
| --- | --- | --- |
| 2021-05-20T19:36:03.517+0000 | `START` | `user@company.com` |
| 2021-05-20T19:35:59.913+0000 | `CREATE` | `user@company.com` |
| 2021-05-27T00:35:51.971+0000 | `START` | `user@company.com` |

## Runtime information

You can view runtime information for a pipeline update, for example, the Databricks Runtime version for the update, This example assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

```sql
SELECT origin.update_id, details:runtime_details:runtime_version:dbr_version FROM event_log_raw WHERE event_type = 'runtime_details'
```

| `update_id` | `dbr_version` |
| --- | --- |
| `1234abcd-ef56-7890-abcd-ef1234abcd56` | 18.0 |
