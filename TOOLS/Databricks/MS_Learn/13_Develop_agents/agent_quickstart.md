---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/agent-quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with agents

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/agent-quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - This quickstart shows you how to build and deploy an agent using a Databricks Apps template.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/agent-quickstart](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/agent-quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Build and deploy your first agent using Databricks Apps templates. In this tutorial you:

- Build and deploy agent from the Databricks Apps UI.
- Chat with the agent using a pre-built chat interface.



## Prerequisites

Enable Databricks Apps in your workspace. See [Set up your Databricks Apps workspace and development environment](<../19_Apps/configure_env.md>).

## Deploy the agent template

Get started by using a pre-built agent template from the [Databricks app templates repository](https://github.com/databricks/app-templates/tree/main/agent-openai-agents-sdk).

This tutorial uses the `agent-openai-agents-sdk` template, which includes:

- An agent created using OpenAI Agent SDK
- Starter code for an agent application with a conversational REST API and an interactive chat UI
- Code to evaluate the agent using MLflow

Install the app template using the Workspace UI. This installs the app and deploys it to a compute resource in your workspace.

1. In your Databricks workspace, click **+ New** > **App**.
2. Click **Agents** > **Agent - OpenAI Agents SDK**.
3. Create a new MLflow experiment with the name `openai-agents-template` and complete the rest of the set up to install the template.
4. After you create the app, click the app URL to open the chat UI.

## Understand the agent application

The agent template demonstrates a production-ready architecture with these key components:

**MLflow AgentServer**: An async FastAPI server that handles agent requests with built-in tracing and observability. The AgentServer provides the `/invocations` endpoint for querying your agent and automatically manages request routing, logging, and error handling.

**OpenAI Agents SDK**: The template uses the OpenAI Agents SDK as the agent framework for conversation management and tool orchestration. You can author agents using any framework. The key is wrapping your agent with MLflow `ResponsesAgent` interface.

**`ResponsesAgent` interface**: This interface ensures your agent works across different frameworks and integrates with Databricks tools. Build your agent using OpenAI SDK, LangGraph, LangChain, or pure Python, then wrap it with `ResponsesAgent` to get automatic compatibility with AI Playground, Agent Evaluation, and Databricks Apps deployment.

**MCP (Model Context Protocol) servers**: The template connects to Databricks MCP servers to access agents to tools and data sources. See [MCPs](<../12_Unity_Gateway/mcp_tools.md>).



## Next steps

**Learn how to author a custom agent**:[Run agents on Databricks Apps using the legacy agent server](<author_agent/_index.md>)
