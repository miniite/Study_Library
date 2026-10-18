---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/03_Step_2_Understand_the_agent_applic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Step 2. Understand the agent application

[← Step 1. Clone the agent app template](<02_Step_1_Clone_the_agent_app_templat.md>) · [Step 3. Add tools to your agent →](<04_Step_3_Add_tools_to_your_agent.md>) · section 3/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The agent template demonstrates a production-ready architecture with these key components. Open the following sections for more details about each component:



Open the following sections for more details about each component:

![Chat icon](<../../_media/chat_icon_1ec6dd_07f128.png>) **Built-in chat UI**

The agent template automatically fetches and runs the [chat app template](<../chat_app.md>) as its frontend. This chat UI is bundled into the same Databricks Apps deployment and served alongside your agent, so there is no additional setup required.

You can customize the chat UI directly in your project. For more details on the chat app's features, including how to enable persistent chat history and user feedback collection, see [Build and share a chat UI with Databricks Apps](<../chat_app.md>).

![Chip icon.](<../../_media/chipicon_d069e3_b4573a.svg>) **MLflow AgentServer**

An async FastAPI server that handles agent requests with built-in tracing and observability. The [AgentServer](https://mlflow.org/docs/latest/genai/serving/agent-server/) provides the `/responses` endpoint for querying your agent and automatically manages request routing, logging, and error handling.

The agent template sets this up for you. It creates the server, connects it to your agent code, and configures your app to launch the server on deployment. Start from the template instead of wiring these pieces together by hand.

![Brackets square icon.](<../../_media/bracketssquareicon_839c8a_dbd622.svg>) **`ResponsesAgent` interface**

Databricks recommends MLflow [`ResponsesAgent`](https://mlflow.org/docs/latest/genai/serving/responses-agent) to build agents. `ResponsesAgent` lets you build agents with any third-party framework, then integrate it with Databricks AI features for robust logging, tracing, evaluation, deployment, and monitoring capabilities.

![ResponsesAgent easily wraps existing agents for Databricks compatibility.](<../../_media/responses_agent_overview_87d0ea_a02ab8.svg>)

To learn how to create a `ResponsesAgent`, see the examples in [MLflow documentation - ResponsesAgent for Model Serving](https://mlflow.org/docs/latest/genai/serving/responses-agent).

`ResponsesAgent` provides the following benefits:

- Advanced agent capabilities

  - **Multi-agent support**
  - **Streaming output**: Stream the output in smaller chunks.
  - **Comprehensive tool-calling message history**: Return multiple messages, including intermediate tool-calling messages, for improved quality and conversation management.
  - **Tool-calling confirmation support**
  - **Long-running tool support**
- Streamlined development, deployment, and monitoring

  - **Author agents using any framework**: Wrap any existing agent using the `ResponsesAgent` interface to get out-of-the-box compatibility with AI Playground, Agent Evaluation, and Agent Monitoring.
  - **Typed authoring interfaces**: Write agent code using typed Python classes, benefiting from IDE and notebook autocomplete.
  - **Automatic tracing**: MLflow automatically aggregates streamed responses in traces for easier evaluation and display.
  - **Compatible with the OpenAI `Responses` schema**: See [OpenAI: Responses vs. ChatCompletion](https://platform.openai.com/docs/guides/responses-vs-chat-completions).

![Robot icon.](<../../_media/roboticon_36d208_705159.svg>) **OpenAI Agents SDK**

The template uses the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) as the agent framework for conversation management and tool orchestration. You can author agents using any framework. The key is wrapping your agent with MLflow `ResponsesAgent` interface.

![Mcp icon.](<../../_media/mcpicon_5324a1_96ed49.svg>) **MCP (Model Context Protocol) servers**

The template connects to Databricks MCP servers to give agents access to tools and data sources. See [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).

## Author agents using AI coding assistants

Databricks recommends using AI coding assistants such as Claude, Cursor, and Copilot to author agents. Use the provided agent skills, in `/.claude/skills`, and the `AGENTS.md` file to help AI assistants understand the project structure, available tools, and best practices. Agents can automatically read those files to develop and deploy the Databricks Apps.
