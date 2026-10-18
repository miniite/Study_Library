---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/06_Monitor_usage_with_audit_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Monitor usage with audit logs

[← Data routing](<05_Data_routing.md>) · [Troubleshooting →](<07_Troubleshooting.md>) · section 6/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account and workspace admins can use the audit log system table (`system.access.audit`) to monitor Genie usage that comes from Slack. When a user sends a message through the Databricks Genie app for Slack, Genie One logs a `createGenieChatResponse` event under the `genieChat` service, and the `request_params.source` field records `slack` as the origin. This lets you distinguish Slack requests from requests made in the Azure Databricks web UI (`webapp`) or through other integrations, such as Microsoft Teams (`teams`).

The following sample query returns the Slack-originated Genie requests from the last 5 days, including the user who asked and the conversation ID:

```sql
SELECT
  event_time,
  user_identity.email AS user_email,
  request_params.conversation_id AS conversation_id
FROM system.access.audit
WHERE service_name = 'genieChat'
  AND action_name = 'createGenieChatResponse'
  AND request_params.source = 'slack'
  AND event_date >= date_add(current_date(), -5)
ORDER BY event_time DESC
```

For the audit log table schema and more sample queries, see [Audit log system table reference](<../../25_Administration/audit_logs.md>). For the full list of Genie One chat events, see [Chat events in Genie One](<../../25_Administration/audit_logs_05dc40/_index.md>).

## Limitations

- You cannot specify which compute (SQL warehouse) the Databricks Genie app for Slack uses. Azure Databricks automatically selects a SQL warehouse that the user is authorized to access.
- When a specific Genie Agent is pinned as the Genie scope, Genie One might rewrite the question before it reaches the pinned agent.
- Feedback (thumbs up or thumbs down) is always sent to Genie One, even when a specific Genie Agent is pinned.
- PrivateLink is not supported.
- The following features are not supported:
  - Sending Azure Databricks notifications to Slack
  - Triggering actions in Azure Databricks from Slack
  - Creating Genie agents or Genie Agents.
