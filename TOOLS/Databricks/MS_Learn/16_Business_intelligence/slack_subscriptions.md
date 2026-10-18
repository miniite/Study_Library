---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/slack_subscriptions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/slack-subscriptions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Slack notifications

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/slack-subscriptions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Slack notifications for AI/BI dashboard subscriptions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/slack-subscriptions](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/slack-subscriptions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI/BI dashboards support sending scheduled snapshots to Slack channels. This allows teams to receive dashboard updates directly in their Slack workspace. This page explains how to create a Slack app and configure a Slack channel as a notification destination. Dashboard editors can then add this notification destination as a subscriber to scheduled dashboards. For information about adding a Slack channel as a subscriber, see [Subscribe a Slack or Microsoft Teams channel](<schedule_subscribe/_index.md>).

Slack subscriptions deliver dashboard snapshots that include:

- A PNG image snapshot of the dashboard visible directly in the channel
- A direct link to open the dashboard in Azure Databricks
- A PDF snapshot attachment in the message thread

![Example of a Slack notification showing a dashboard snapshot](<../_media/slack_notification_786a73_148e1e.png>)

## Requirements

You must have the following permissions:

- You must be a Azure Databricks workspace admin to configure notification destinations.
- You must have the appropriate permissions to create and install apps in your Slack workspace.

During the setup process, you collect authentication credentials from Slack to configure the Azure Databricks notification destination.

After you configure the notification destination, any user with CAN EDIT permissions on a dashboard can add the Slack destination as a subscriber to schedules they manage.

## Step 1: Create and configure a Slack app

Create a Slack app for your workspace and configure the necessary permissions.

### Create the Slack app

1. Go to [Your apps](https://api.slack.com/apps) in the Slack API documentation. You may be prompted to sign in to your Slack workspace.
2. Click **Create an app**.
3. Click **From a manifest** or **From scratch**, depending on whether you have a manifest file to add your app's basic information, or if you want to create it using Slack's configuration UI. See Slack's documentation about [Configuring apps with app manifests](https://docs.slack.dev/app-manifests/configuring-apps-with-app-manifests/) for instructions about creating from a manifest.

After you create the app, the Slack app settings page opens automatically.

### Add required OAuth scopes

1. In the sidebar, under **Features**, click **OAuth and Permissions**.
2. Scroll down to **Scopes**.
3. Under **Bot Token Scopes**, click **Add an OAuth Scope**.
4. Add the following scopes:
   - `incoming-webhook`
   - `files:write`
   - `files:read`
   - `chat:write`

### Install the app in your workspace

1. In the Slack app settings sidebar, under **Settings**, click **Install App**.
2. Click **Install** or **Request to Install**.
3. Select a destination channel in your workspace.
4. Click **Allow** to complete the installation.

### Verify the app has been added to your destination channel

1. In your Slack workspace, open the destination channel. Click the channel name near the top of the window.
2. Click the **Integrations** tab.

   ![Channel details in a Slack workspace.](<../_media/confirm_slack_destination_d71779_6bd374.png>)
3. Under **Apps**, confirm that you see the bot you just created. If you don't see it, click **Add apps** and add it.

### Retrieve authentication credentials

You need the following information from the Slack app to configure the Azure Databricks notification destination:

1. **Bot User OAuth Token**:
   - Navigate to **OAuth & Permissions** in the Slack app settings.
   - Copy the **Bot User OAuth Token**.
2. **Webhook URL**:
   - Navigate to **Incoming Webhooks** in the Slack app settings.
   - Copy the **Webhook URL** for your destination channel.

### Get the Slack channel ID

1. In your Slack workspace, navigate to the destination channel.
2. Click the channel name to open channel details.
3. Copy the **Channel ID** from the channel details.

## Step 2: Configure the notification destination in Azure Databricks

Create a notification destination in your Azure Databricks workspace that points to your Slack channel.

1. Log in to your Azure Databricks workspace.
2. Click your username in the upper right corner of the workspace.
3. Select **Settings** from the dropdown.
4. In the **Workspace admin** section, click the **Notifications** tab.
5. Click **Manage** in the **Notification destinations** section.
6. Click **Add destination**.
7. Select **Slack** from the destination type dropdown.
8. Enter the following information:
   - **Destination name**: A descriptive name for this Slack destination
   - **Slack Webhook URL**: The webhook URL from your Slack app
   - **OAuth Token**: The Bot User OAuth Token from your Slack app
   - **Slack Channel ID**: The channel ID from your Slack workspace
9. Click **Create**.

Users can now add this Slack notification destination as a subscriber to dashboard schedules.

For instructions on subscribing Slack channels to dashboard schedules, see [Subscribe a Slack or Microsoft Teams channel](<schedule_subscribe/_index.md>).

## Troubleshooting

Use the following to troubleshoot common errors with Slack notifications.

### Missing PDF attachment

If the Slack notification appears without a PDF attachment, verify that:

- The OAuth token is correctly configured in the notification destination
- The channel ID matches the destination channel
- The Slack app has the required `files:write` scope

### Notification not appearing

If notifications do not appear in your Slack channel:

- Verify the webhook URL is correct and matches the destination channel
- Check that the Slack app is installed in the workspace
- Ensure the bot has been added to the destination channel
- Confirm the schedule is active and not paused

## Next steps

- Subscribe Slack channels to dashboard schedules. See [Subscribe a Slack or Microsoft Teams channel](<schedule_subscribe/_index.md>)
- Configure email notification destinations. See [Manage notification destinations](<../25_Administration/notification_destinations/_index.md>)
