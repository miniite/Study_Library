---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/teams_agent/04_Step_4_Deploy_bot_code_to_Azure_We"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an agent to Microsoft Teams - Step 4. Deploy bot code to Azure Web App

[← Step 3. Create OAuth federation policy in Databricks](<03_Step_3_Create_OAuth_federation_pol.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect an agent to Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create an agent that interacts with Microsoft Teams using OAuth On Behalf Of authentication through Azure Bot Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deploy the bot application code to your Azure Web Application to complete the integration.

### Clone the bot repository

Clone the repository containing the bot code that manages OAuth flow authentication, Databricks token exchange, and agent interaction:

```bash
git clone https://github.com/databricks-solutions/teams-databricks-bot-service.git
```

### Install Azure CLI

Install the Azure CLI for your platform:

- **Windows**: [Install Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest&pivots=winget)
- **macOS**: [Install Azure CLI on macOS](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-macos?view=azure-cli-latest)
- **Linux**: [Install Azure CLI on Linux](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?view=azure-cli-latest&pivots=apt)

### Deploy the application

1. Log in to your Azure account:

   ```bash
   az login
   ```

   A web browser opens for authentication. Choose the same subscription that you used to create the Azure resources.
2. In a terminal, navigate to the **teams-bot** folder of the cloned repository: `cd databricks-bot-service/teams-bot/`
3. Deploy the bot code to the web application:

   ```bash
   az webapp up --resource-group <resource_group> --name <web_app_name> --runtime "PYTHON:3.13" --sku B1
   ```

   Replace `<resource_group>` with your Azure resource group name and `<web_app_name>` with your web application name.

   The build and start process takes several minutes. When the process completes, you see JSON output with information about the app and uploaded source code.

## Step 5. Test the bot

Test the bot integration using the Azure Bot Service Web Chat:

1. Navigate to **Settings** > **Test in Web Chat** in your Azure Bot resource.
2. Type "Hello" to see the sign-in button.
3. After you sign in, you see the message "You are now logged in."
4. Ask questions related to your bot's domain. The bot returns answers from your Databricks agent.

![Test the bot in Azure bot services](<../../_media/test_azure_bot_0e570d_fe42c0.png>)

## Next steps

- Learn about [Authentication for agents](<../agent_authentication_model_serving/_index.md>)
- Review [MCPs](<../../12_Unity_Gateway/mcp_tools.md>)
- Explore [UC HTTP connections](<../../06_Data_guides/http/_index.md>)
- Read [Microsoft Bot Framework documentation](https://learn.microsoft.com/en-us/azure/bot-service/)
