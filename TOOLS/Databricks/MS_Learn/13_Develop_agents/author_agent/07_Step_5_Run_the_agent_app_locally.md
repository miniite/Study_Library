---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/07_Step_5_Run_the_agent_app_locally"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Step 5. Run the agent app locally

[← Advanced authoring topics](<06_Advanced_authoring_topics.md>) · [Step 6. Configure authentication →](<08_Step_6_Configure_authentication.md>) · section 7/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set up your local environment:

1. Install `uv` (Python package manager), `nvm` (Node version manager), and the Databricks CLI:

   - [`uv` installation](https://docs.astral.sh/uv/getting-started/installation/)
   - [`nvm` installation](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)
   - Run the following to use Node 20 LTS:

     ```bash
     nvm use 20
     ```
   - [`databricks CLI` installation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install)
2. Change directory to the `agent-openai-agents-sdk` folder.
3. Run the provided quickstart scripts to install dependencies, set up your environment, and start the app.

   ```bash
   uv run quickstart
   uv run start-app
   ```

In a browser, go to `http://localhost:8000` to open the built-in chat UI and start chatting with the agent.
