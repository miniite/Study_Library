---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notification_destinations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage notification destinations

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure notification destinations for your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page teaches you how to create and configure notification destinations for your workspace.

System notifications are messages that tell you when your workflow experiences a run event (start, success, and failure). By default, notifications are sent to user email addresses, but admins can configure alternate notification destinations using webhooks or the [Databricks Genie app for Slack and Microsoft Teams (Beta)](#databricks-app-destinations). This allows you to build event-driven integrations with Azure Databricks.

Admins can also configure notification destinations to receive access requests from workspace users, such as privilege requests on Unity Catalog objects.

You must be an Azure Databricks workspace admin to manage notification destinations. After a destination is configured, it is available to all users.

## Sections (read in order)

1. [Networking requirements](<01_Networking_requirements.md>)
2. [Use different credentials for each destination](<02_Use_different_credentials_for_each.md>)
3. [OAuth authentication for webhook destinations](<03_OAuth_authentication_for_webhook_d.md>)
4. [Slack and Microsoft Teams Genie app destinations](<04_Slack_and_Microsoft_Teams_Genie_ap.md>)
