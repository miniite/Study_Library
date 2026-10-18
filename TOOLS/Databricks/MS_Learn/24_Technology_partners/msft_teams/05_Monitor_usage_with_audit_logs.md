---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/05_Monitor_usage_with_audit_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Monitor usage with audit logs

[← Data routing](<04_Data_routing.md>) · [Required app permissions on Microsoft →](<06_Required_app_permissions_on_Micros.md>) · section 5/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account and workspace admins can use the audit log system table (`system.access.audit`) to monitor Genie usage that comes from Microsoft Teams. When a user sends a message through the Databricks Genie app in Microsoft Teams, Genie One logs a `createGenieChatResponse` event under the `genieChat` service, and the `request_params.source` field records `teams` as the origin. This lets you distinguish Microsoft Teams requests from requests made in the Azure Databricks web UI (`webapp`) or through other integrations, such as Slack (`slack`).

The following sample query returns the Microsoft Teams-originated Genie requests from the last 5 days, including the user who asked and the conversation ID:

```sql
SELECT
  event_time,
  user_identity.email AS user_email,
  request_params.conversation_id AS conversation_id
FROM system.access.audit
WHERE service_name = 'genieChat'
  AND action_name = 'createGenieChatResponse'
  AND request_params.source = 'teams'
  AND event_date >= date_add(current_date(), -5)
ORDER BY event_time DESC
```

For the audit log table schema and more sample queries, see [Audit log system table reference](<../../25_Administration/audit_logs.md>). For the full list of Genie One chat events, see [Chat events in Genie One](<../../25_Administration/audit_logs_05dc40/_index.md>).
