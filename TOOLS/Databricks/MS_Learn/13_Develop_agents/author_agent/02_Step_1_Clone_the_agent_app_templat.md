---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/02_Step_1_Clone_the_agent_app_templat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Step 1. Clone the agent app template

[← How this approach compares to Agent Server and Agent Runtime](<01_How_this_approach_compares_to_Agen.md>) · [Step 2. Understand the agent application →](<03_Step_2_Understand_the_agent_applic.md>) · section 2/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Get started by using a pre-built agent template from the [Databricks app templates repository](https://github.com/databricks/app-templates/tree/main/agent-openai-agents-sdk).

This tutorial uses the `agent-openai-agents-sdk` template, which includes:

- An agent created using OpenAI Agent SDK
- Starter code for an agent application with a conversational REST API and an interactive chat UI
- Code to evaluate the agent using MLflow

Choose one of the following paths to set up the template:

### Workspace UI

Install the app template using the Workspace UI. This installs the app and deploys it to a compute resource in your workspace. You can then sync the application files to your local environment for further development.

1. In your Databricks workspace, click **+ New** > **App**.
2. Click **Agents** > **Custom Agent (OpenAI SDK)**.
3. Create a new MLflow experiment with the name `openai-agents-template` and complete the rest of the set up to install the template.
4. After you create the app, click the app URL to open the chat UI.

After you create the app, download the source code to your local machine to customize it:

1. Copy the first command under **Sync the files**

   ![Sync files Databricks Apps](<../../_media/sync_files_f63f45_659bf1.png>)
2. In a local terminal, run the copied command.

### Clone from GitHub

To start from a local environment, clone the agent template repository and open the `agent-openai-agents-sdk` directory:

```bash
git clone https://github.com/databricks/app-templates.git
cd app-templates/agent-openai-agents-sdk
```
