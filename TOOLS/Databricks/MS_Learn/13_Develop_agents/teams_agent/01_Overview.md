---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/teams_agent/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an agent to Microsoft Teams - Overview

[← overview](<_index.md>) · [Step 2. Configure Azure resources →](<02_Step_2_Configure_Azure_resources.md>) · section 1/4 of [Connect an agent to Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create an agent that interacts with Microsoft Teams using OAuth On Behalf Of authentication through Azure Bot Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connecting a Databricks agent to Microsoft Teams requires coordination across three platforms: Databricks, Azure, and Microsoft Teams. At a high level, you complete the following steps:

1. **Create an agent in Databricks**: Build and deploy an agent to a serving endpoint.
2. **Configure Azure resources**: Set up Azure Bot Service, Azure App Service, and configure OAuth authentication settings.
3. **Create an OAuth federation policy**: Enable secure token exchange between Microsoft Entra ID and Databricks.
4. **Deploy the bot code**: Deploy the application code that connects Teams to your Databricks agent.
5. **Test the integration**: Verify that users can authenticate and interact with your agent through Teams.

## Requirements

Before you begin, verify you have:

- Workspace admin privileges to create Unity Catalog connections and deploy agents
- Access to an Azure subscription where you can create resources
- Databricks admin permissions to create OAuth federation policies
- Access to a Microsoft Teams workspace for testing

## Step 1. Create an agent in Databricks

Create an agent in Databricks that processes queries from Microsoft Teams. This agent serves as the core intelligence of your chatbot and handles the following tasks:

- Processes user queries from Teams
- Interacts with Databricks services for data retrieval and computation
- Returns relevant responses to the Teams interface

To create an agent, see [Author an agent and deploy it on Model Serving](<../author_agent_model_serving/_index.md>). After you create your agent, [deploy it to a serving endpoint](<../deploy_agent/_index.md>).

Note the serving endpoint URL because you need it when you configure the Azure web application environment variables.
