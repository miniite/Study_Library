---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/teams_subscriptions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Microsoft Teams notifications

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Microsoft Teams notifications for AI/BI dashboard subscriptions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI/BI dashboards support sending scheduled snapshots to Microsoft Teams channels. This allows teams to receive dashboard updates directly in their Teams workspace. This page explains how to create a Microsoft Teams app and configure a Teams channel as a notification destination. Dashboard editors can then add this notification destination as a subscriber to scheduled dashboards. For information about adding a Teams channel as a subscriber, see [Subscribe a Slack or Microsoft Teams channel](<../schedule_subscribe/_index.md>).

Teams subscriptions deliver dashboard snapshots that include:

- A PNG image snapshot of the dashboard visible directly in the channel
- A direct link to open the dashboard in Azure Databricks
- A PDF snapshot attachment in the message thread

![Example of a Teams notification showing a dashboard snapshot](<../../_media/teams_notification_9a9a64_dbcc1a.png>)

## Sections (read in order)

1. [Requirements + Step 1: Create and configure a Microsoft Teams app](<01_Requirements_Step_1_Create_and_con.md>)
2. [Step 2: Configure the notification destination in Azure Databricks](<02_Step_2_Configure_the_notification.md>)
3. [Troubleshooting](<03_Troubleshooting.md>)
