---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/teams_subscriptions/01_Requirements_Step_1_Create_and_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Microsoft Teams notifications - Requirements + Step 1: Create and configure a Microsoft Teams app

[← overview](<_index.md>) · [Step 2: Configure the notification destination in Azure Databricks →](<02_Step_2_Configure_the_notification.md>) · section 1/3 of [Configure Microsoft Teams notifications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to configure Microsoft Teams notifications for AI/BI dashboard subscriptions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

You must have the following permissions:

- You must be an Azure Databricks workspace admin to configure notification destinations.
- You must have the appropriate permissions to register apps and grant admin consent in Microsoft Entra ID. You must also be able to create an Azure Bot resource in the Azure Portal, and to add a Teams app and create Power Automate workflows in Microsoft Teams.

During the setup process, you collect authentication credentials from Microsoft to configure the Azure Databricks notification destination.

After you configure the notification destination, any user with CAN EDIT permissions on a dashboard can add the Teams destination as a subscriber to schedules they manage.

Register a Microsoft Entra ID app, create an Azure Bot associated with that app, and add a Teams app for the bot to your channel.

Note

Earlier versions of this procedure configured permissions on the Microsoft Entra ID app associated with a Microsoft Copilot Studio agent. This is no longer supported. As of March 18, 2026, Copilot Studio automatically creates agents with managed Entra Agent IDs that you can't manually modify. Use the following steps to register your own Microsoft Entra ID app instead. For background, see [Recreate Copilot Studio agents with Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/migrate-copilot-studio-agents-to-agent-id).

### Register a Microsoft Entra ID app

1. Go to the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Click **Applications > App registrations > New registration**.
3. Enter a name for the app and click **Register**.
4. On the app's **Overview** page, copy the **Application (client) ID**. You need this value to create the Azure Bot and to configure the Azure Databricks notification destination.

### Configure app permissions in Microsoft Entra ID

1. In the Microsoft Entra admin center, with your app registration selected, click **API permissions** in the left sidebar.
2. Click **Add a permission**.
3. In **Microsoft APIs**, click **Microsoft Graph > Application permissions**.
4. Add the following permissions:
   - `Files.Read.All`
   - `Sites.ReadWrite.All`
5. Click **Add permissions**.
6. Click **Grant admin consent** to grant the permissions for your organization.

### Create an authentication secret

1. In the Microsoft Entra admin center, with your app registration selected, click **Certificates & secrets**.
2. Click **Client secrets > New client secret**.
3. Enter a description and select an expiration period.
4. Click **Add**.
5. Copy the **Value** of the newly created secret. This value is displayed only once and you need it to configure the Azure Databricks notification destination.

### Get the tenant ID

1. In the Microsoft Entra admin center, with your app registration selected, navigate to **Overview**.
2. Copy the **Directory (tenant) ID**. You need this value to configure the Azure Databricks notification destination.

### Create an Azure Bot for the app

Create an Azure Bot resource that uses the Microsoft Entra ID app you registered.

1. Go to the [Azure Portal](https://portal.azure.com/) and click **Create a resource**.
2. Search for `Azure Bot`, select the **Azure Bot** card, and click **Create**.
3. Under **Microsoft App ID**, select **Use existing app registration** and enter the **Application (client) ID** of the app you registered.
4. Complete the remaining required fields, then click **Review + create > Create**.
5. When the deployment completes, click **Go to resource**.

### Connect the bot to Microsoft Teams

Add the Microsoft Teams channel to the bot, then create a Teams app for the bot and add it to your channel. For the full procedure, see [Connect a bot to Microsoft Teams](https://learn.microsoft.com/en-us/azure/bot-service/channel-connect-teams) in the Azure Bot Service documentation.

1. In the Azure Bot resource, open **Settings > Channels** and click **Microsoft Teams**.
2. Agree to the terms of service. On the **Messaging** tab, select the cloud environment for your bot, then click **Apply**.
3. Create a Teams app for the bot, package it, and upload it to Microsoft Teams. For instructions, see [Publish your bot in Teams](https://learn.microsoft.com/en-us/azure/bot-service/channel-connect-teams#publish-your-bot-in-teams).
4. Add the Teams app to the channel where you want to receive dashboard notifications.

### Get the Teams channel URL

1. In Microsoft Teams, navigate to the destination channel.
2. Click the hamburger menu **•••** next to the channel name.
3. Click **Copy link**. Ensure to copy the channel URL and not the Teams URL. You need this URL to configure the Azure Databricks notification destination.

### Create an incoming webhook for the channel

Note

Microsoft retired Office 365 connectors, including the classic **Incoming Webhook** connector, in Microsoft Teams. Create the webhook with a Microsoft Power Automate workflow instead. For background, see [Retirement of Office 365 connectors within Microsoft Teams](https://devblogs.microsoft.com/microsoft365dev/retirement-of-office-365-connectors-within-microsoft-teams/).

1. Follow the Microsoft steps to [create an incoming webhook with Workflows for Microsoft Teams](https://support.microsoft.com/office/8ae491c7-0394-4861-ba59-055e33f75498), using the **Send webhook alerts to a channel** template and selecting the destination channel.
2. Copy and save the generated webhook URL. You need this URL to configure the Azure Databricks notification destination.
