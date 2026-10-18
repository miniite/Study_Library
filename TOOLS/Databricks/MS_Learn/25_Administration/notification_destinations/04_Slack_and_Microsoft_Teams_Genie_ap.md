---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notification_destinations/04_Slack_and_Microsoft_Teams_Genie_ap"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage notification destinations - Slack and Microsoft Teams Genie app destinations

[← OAuth authentication for webhook destinations](<03_OAuth_authentication_for_webhook_d.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage notification destinations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure notification destinations for your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Destination Type Databricks App Slack** or **Destination Type Databricks App Teams** from the **Previews** page. See  [Manage workspace-level previews](<../manage_previews.md#workspace>).

Use the Databricks Genie app to connect your Slack workspace or Microsoft Teams tenant to your Azure Databricks workspace. Then select an available channel as a notification destination.

You can use Genie app destinations with the following features:

- [SQL alerts](<../../09_Data_warehousing/create.md>): Slack and Microsoft Teams.
- [Unity Catalog access requests](<../../27_Unity_Catalog/access_request_destinations.md>): Slack and Microsoft Teams.
- Model Serving endpoint notifications: Slack.

### Create a Genie app destination

Before creating a Genie app destination, you must install the Databricks Genie app for Slack or Microsoft Teams, connect it to your Azure Databricks workspace, and add it to the channel that receives notifications. For details on app installation and connection steps, see [Slack](<../../24_Technology_partners/genie_slack/_index.md>) or [Microsoft Teams](<../../24_Technology_partners/msft_teams/_index.md>).

To create a Genie app destination:

1. In **Settings** > **Notifications**, click **Manage**, then **+Add destination**.
2. For **Type**, select **Slack** or **Microsoft Teams**, then select **Using Databricks App**.
3. Enter a name for the destination.
4. Select the workspace or tenant and the channel:

   - For Slack, select the **Slack Workspace** and **Channel**.
   - For Microsoft Teams, select the **Tenant** and **Channel**. The tenant selector identifies each tenant by the last six characters of its tenant ID.

   If no Slack workspaces or Microsoft Teams tenants are connected, click **Connect a Slack workspace** or **Connect a Teams tenant**, respectively, and complete the Genie app setup. Return to the destination form and click **Refresh**. If you just added the Genie app to a channel, click **Reload channels** to update the channel list.
5. Click **Create**.

## PagerDuty destination

To set up a PagerDuty destination:

1. In PagerDuty, add an integration to your service and select the **Events API V2** integration type.
2. Copy the integration key that PagerDuty generates for the integration.
3. In Azure Databricks, paste the integration key into the PagerDuty notification destination.

## Add a webhook to a job

After configuring destinations, you can access them in a job's **Job notifications** settings. For more information, see [Add notifications on a job](<../../07_Data_Engineering/notifications.md>).

Each job supports up to three system destinations per event type. When configuring job notifications, email addresses must be entered manually.

## Limitations

Notification destinations currently has the following limitations:

- Email notification destinations have a 1,300-character limit on the recipient address length.
- For custom notification bodies, non-email destinations such as Slack and Microsoft Teams do not support HTML formatting. Some notification destinations support markdown.
- For jobs, email destinations must be manually set in the job's settings.
