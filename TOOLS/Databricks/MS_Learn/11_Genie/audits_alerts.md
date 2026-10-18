---
id: "TOOLS/Databricks/MS_Learn/11_Genie/audits_alerts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/audits-alerts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Genie Agent usage with audit logs and alerts

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/audits-alerts)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor Genie Agent usage and user feedback using Azure Databricks audit logs. Includes sample SQL queries that workspace admins can run against the audit log system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/audits-alerts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/audits-alerts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor Genie Agent usage and user feedback with Azure Databricks audit logs and create alerts on agent activity. This page provides sample SQL queries that workspace admins can run against the audit logs system table, which stores records for all audit events from workspaces in your region.

Note

Genie Agents were formerly known as Genie Spaces.

See [Audit log system table reference](<../25_Administration/audit_logs.md>). For a comprehensive reference of available audit log services and events, see [Diagnostic log reference](<../25_Administration/audit_logs_05dc40/_index.md>).

## Monitor Genie Agents

The examples in this section demonstrate how to retrieve audit logs for common questions about Genie Agent activity.

### Monitor feedback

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

### Monitor requests for review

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

## Set up alerts

You can set alerts to help automate this type of monitoring. To set up an alert, save the query you want to monitor. Then, follow the steps in [Create an alert](<../09_Data_warehousing/create.md#create-alert>) to set an alert on a specific threshold.
