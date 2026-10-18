---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/teams_subscriptions/02_Step_2_Configure_the_notification"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Microsoft Teams notifications - Step 2: Configure the notification destination in Azure Databricks

[← Requirements + Step 1: Create and configure a Microsoft Teams app](<01_Requirements_Step_1_Create_and_con.md>) · [Troubleshooting →](<03_Troubleshooting.md>) · section 2/3 of [Configure Microsoft Teams notifications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure Microsoft Teams notifications for AI/BI dashboard subscriptions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a notification destination in your Azure Databricks workspace that points to your Microsoft Teams channel.

1. Log in to your Azure Databricks workspace.
2. Click your username in the upper right corner of the workspace.
3. Select **Settings** from the dropdown.
4. In the **Workspace admin** section, click the **Notifications** tab.
5. Click **Manage** in the **Notification destinations** section.
6. Click **Add destination**.
7. Select **Microsoft Teams** from the destination type dropdown.
8. Enter the following information:

   - **Name**: A descriptive name for this Teams channel destination
   - **Microsoft teams Webhook URL**: The webhook URL from the Teams incoming webhook
   - **App ID**: The **Application (client) ID** from your Microsoft Entra ID app registration
   - **Auth Secret**: The client secret value from Microsoft Entra ID
   - **Channel URL**: The channel URL from Microsoft Teams
   - **Tenant ID**: The Directory (tenant) ID from Microsoft Entra ID
9. Click **Create**.

![Create new teams destination.](<../../_media/create_new_destination_3f3943_9cef5b.png>)

Users can now add this Teams notification destination as a subscriber to dashboard schedules.

For instructions on subscribing Teams channels to dashboard schedules, see [Subscribe a Slack or Microsoft Teams channel](<../schedule_subscribe/_index.md>).
