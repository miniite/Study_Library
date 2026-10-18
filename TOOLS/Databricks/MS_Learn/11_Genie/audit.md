---
id: "TOOLS/Databricks/MS_Learn/11_Genie/audit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/audit"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Genie Agents usage with audit logs and alerts

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/audit)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use audit logs to monitor Genie Agent activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/audit](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/audit); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Warning

Due to an outage, some dashboard audit logs might be missing for the period October 16, 2025 – November 19, 2025.

This page has sample queries that workspace admins can use to monitor activity associated with Genie Agents. All queries access the audit logs table, which is a system table that stores records for all audit events from workspaces in your region.

See [System tables reference](<../25_Administration/system_tables/_index.md>). For a comprehensive reference of available audit log services and events, see [Diagnostic log reference](<../25_Administration/audit_logs_05dc40/_index.md>).

Note

For information about monitoring dashboard usage, see [Monitor dashboard usage](<../16_Business_intelligence/monitor_usage.md>).

## Track Genie Agent interactions

The examples in this section demonstrate how to retrieve audit logs for common questions about Genie Agent activity.

### Query for feedback

The following query returns [feedback ratings](<monitor/02_Review_responses.md#response-feedback>) submitted for the Genie Agents in your workspace from the past 30 days. The columns in the query include the `space_id` and the email address of the user who submitted the feedback, along with all other columns from the system table.

```sql
SELECT
  user_identity.email as user_email,
  action_name,
  request_params.space_id,
  request_params.feedback_rating,
  *
FROM
  system.access.audit
WHERE
  service_name = 'aibiGenie'
  AND action_name = 'updateConversationMessageFeedback'
  AND event_date >= current_date() - interval 30 days
```

### Return requests for review

The following query returns [request for review](<monitor/02_Review_responses.md#response-feedback>) activity from Genie Agents over the past 30 days. It includes the `space_id`, the email address of the user who added the comment, the type of action, and all other columns from the source table.

```sql
SELECT
  user_identity.email as user_email,
  action_name,
  request_params.space_id,
  *
FROM
  system.access.audit
WHERE
    service_name = 'aibiGenie'
    AND action_name = 'createConversationMessageComment'
    AND event_date >= current_date() - interval 30 days
```

### API response codes

The following query returns a count of Genie API requests grouped by HTTP response status code for the past 30 days. Use it to monitor success rates, spot errors (such as 5xx), and track activity for conversation start and create message actions. Results include the date and time to the minute so you can correlate errors with request volume per minute.

```sql
SELECT
  date_trunc('minute', event_time) as event_minute,
  response.status_code,
  COUNT(*) as request_count
FROM
  system.access.audit
WHERE
  service_name = 'aibiGenie'
  AND action_name IN ('genieStartConversationMessage', 'genieCreateConversationMessage')
  AND event_date >= current_date() - interval 30 days
GROUP BY
  date_trunc('minute', event_time),
  response.status_code
ORDER BY
  event_minute,
  response.status_code
```

## Set up alerts

You can set alerts to automate this type of monitoring. See [Create an alert](<../09_Data_warehousing/create.md#create-alert>) to learn how to set an alert on a specific threshold.
