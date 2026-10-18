---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/teams_agent/02_Step_2_Configure_Azure_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an agent to Microsoft Teams - Step 2. Configure Azure resources

[← Overview](<01_Overview.md>) · [Step 3. Create OAuth federation policy in Databricks →](<03_Step_3_Create_OAuth_federation_pol.md>) · section 2/4 of [Connect an agent to Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create an agent that interacts with Microsoft Teams using OAuth On Behalf Of authentication through Azure Bot Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The integration requires specific Azure resources to support authentication and deploy the Teams bot components.

Create the following Azure resources to support the Teams bot integration. All resources must be in the same Azure region.

Note

Save the Microsoft App ID, App Tenant ID, and client secret as you create these resources because you need them for later configuration steps.

### Create a resource group

1. Navigate to the [Azure portal](https://portal.azure.com/).
2. Click **Create a resource**.
3. Search for **Resource Group** and select it.

   Important

   All Azure resources you create must be in the same region as your resource group.

Configure the resource group:

1. Choose your Azure subscription.
2. Enter a name for the resource group.
3. Select an Azure region (for example, East US).
4. Click **Review + Create**, then click **Create**.

### Create an App Service Plan

1. In the Azure portal, click **Create a resource**.
2. Search for **App Service Plan** and select it.

Configure the App Service Plan:

1. Choose your Azure subscription.
2. Select the resource group you created.
3. Enter a name for the App Service Plan.
4. Select **Linux** as the operating system.
5. Select the same region as your resource group.
6. For **Pricing Plan**, select **Basic B1**.
7. Click **Review + Create**, then click **Create**.

### Create a Web App

1. In the Azure portal, click **Create a resource**.
2. Search for **Web App** and select it.

Configure the Web App:

1. Choose your Azure subscription.
2. Select the resource group you created.
3. Enter a name for the Web App.
4. Set **Publish** to **Code**.
5. Select **Python 3.13** as the runtime stack.
6. Select the same Azure region as your other resources.
7. Turn **Secure Unique Default Hostname** to **On**.
8. Click **Review + Create**, then click **Create**.

### Create an Azure Bot

1. In the Azure portal, click **Create a resource**.
2. Search for **Azure Bot** and select it.

Configure the Azure Bot:

1. Enter a bot handle (name).
2. Choose your Azure subscription.
3. Select the resource group you created.
4. Set **Data residency** to **Global**.
5. Set **Pricing Plan** to **Free**.
6. Set **Type of App** to **Single Tenant**.
7. Set **Creation Type** to **Create new Microsoft App ID**.
8. Leave **Service management reference** blank.
9. Click **Review + Create**, then click **Create**.

After the Azure Bot is created, configure its settings:

1. Navigate to your Azure Bot resource.
2. Under **Settings**, select **Configuration**.
3. Set the **Messaging endpoint** to `https://<your-webapp-name>.azurewebsites.net/api/messages`.

   Replace `<your-webapp-name>` with your Web App name. You can confirm the URL by checking the default domain in your Web App resource.
4. Click **Apply**.
5. Copy and save the **Microsoft App ID** and **App Tenant ID**.
6. Next to **Microsoft App ID**, click **Manage Password**.
7. Click **New client secret** to create a new client secret.
8. Copy and save the client secret value. You cannot view this value again after you leave the page.

Important

You will see an existing client secret when you navigate to the page, but you must create a new one for this integration.

![Configure Azure bot](<../../_media/azure_bot_teams_config_d08cdd_5a38ce.png>)

### Configure the Microsoft Teams channel

1. In your Azure Bot resource, under **Channels**, select **Microsoft Teams**.
2. Accept the Terms of Service.

After you complete these steps, you have created and configured the following resources:

- **Resource group**: A logical container for related Azure resources
- **App service plan**: A configuration for compute resources that defines how applications run
- **Web application**: Hosts the bot code
- **Azure bot**: A service that enables channel activation for interacting with the bot
- **Azure application**: Manages authentication configurations including client secrets, keys, scopes, and tokens

### Configure Azure application for OAuth

Configure your Azure application to enable OAuth 2.0 authentication on behalf of the user.

1. In the Azure portal, navigate to your Azure application for the bot.

In the **Authentication** section, add a redirect URL:

1. Click **Add a platform** > **Web**.
2. Add redirect URI: `https://token.botframework.com/.auth/web/redirect`
3. Click **Configure**.

   ![Redirect URL](<../../_media/add_redirect_url_67d027_f62d49.png>)

In the **Token configuration** section, add an optional claim for the access token:

1. Click **Add optional claim** > **Access token**.
2. Search for and select the `preferred_username` claim.

In the **Expose an API** section, create a scope:

1. Set the **Application ID URI** to `api://<app_id>` (use your application/client ID).
2. Click **Save** > **Add a scope**.
3. Configure the scope:
   - **Scope name**: `access_as_user`
   - **Who can consent**: Admins and users
   - **Admin consent display name**: Access API as signed-in user
   - **Admin consent description**: Allow the application to access the API as a user
   - **User consent display name**: Access API as you
   - **User consent description**: Allow the application to access the API as you

In the **API permissions** section, add Microsoft Graph permissions:

1. Click **Add a permission** > **Microsoft Graph** > **Delegated permissions**.
2. Select `email`, `openid`, and `profile` permissions.

In the **Manifest** section, verify the access token version:

1. Locate the `api` key in the manifest JSON.
2. Ensure that `requestedAccessTokenVersion` is set to `2`. If it is not, change it to `2` and save.

![Verify access token version](<../../_media/verify_access_token_8696f0_9019b2.png>)

### Configure Azure Bot OAuth connection

Configure the OAuth connection in your Azure Bot resource:

1. In your Azure Bot, navigate to **Settings** > **Configuration**> **Add OAuth Connection Settings**.
2. Configure the connection:

   - **Name**: Choose a descriptive name (you use this in the web app configuration)
   - **Service Provider**: Azure Active Directory v2
   - **Client ID**: Your Azure bot application/client ID
   - **Client secret**: The secret you created for the application
   - **Tenant ID**: Your organization's tenant ID
   - **Scopes**: `api://<app_id>/access_as_user` (use your Azure application/client ID)
3. Click **Save**.

   ![Add OAuth connection to Azure bot](<../../_media/azure_bot_oauth_connection_413197_6b552f.png>)

### Configure Web Application for agent integration

Configure the Web Application environment variables and startup command for Databricks agent integration:

1. Navigate to **Settings** > **Environment Variables** in your web application.
2. Add the following Databricks agent variables:

| Variable name | Value | Description |
| --- | --- | --- |
| `ConnectionName` | `<oauth_connection_name>` | The name of the OAuth connection created in the Azure Bot |
| `DATABRICKS_HOST` | `<databricks_workspace_url>` | The URL of the Databricks workspace where the agent serving endpoint runs (for example, `https://adb-1234567890123456.7.azuredatabricks.net`) |
| `MicrosoftAppID` | `<microsoft_app_id>` | The client ID/application ID of the Azure Bot (saved earlier) |
| `MicrosoftAppPassword` | `<client_secret>` | The client secret you created for the application (saved earlier) |
| `MicrosoftAppType` | `singletenant` | Application type |
| `MicrosoftTenantId` | `<tenant_id>` | Your organization's tenant ID (saved earlier) |
| `SERVING_ENDPOINT_NAME` | `<endpoint_name>` | The name of the serving endpoint running in your Databricks workspace |
| `SCM_DO_BUILD_DURING_DEPLOYMENT` | `True` | Installs and builds dependencies during deployment |
| `WEBSITE_HTTPLOGGING_RETENTION_DAYS` | `3` | Retains logs for 3 days |

![Set environment variables for the bot](<../../_media/azure_bot_env_vars_6d2278_3b1b33.png>)

1. Click **Save**.
2. Navigate to **Settings** > **Configuration**.
3. Set the **Startup command** to: `python3 app.py`
4. Click **Save**.

Note

The startup command `python3 app.py` is configured to work with the Databricks agent bot code that you deploy in a later step. This differs from other Azure bot configurations that may use different startup commands.

![Update the startup command to run the Databricks agent](<../../_media/azure_bot_startup_command_29ae2e_c9d2cc.png>)
