---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/faq"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/faq"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks FAQ

**Learn page** · `faq` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/faq)

<!-- explainer:start -->
> **From Microsoft Learn** - Answers to common questions about Agent Bricks: what it is, who it is for, how it relates to Genie Agents, Genie One, and Omnigent, and how to build, deploy, and query agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/faq](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/faq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Answers to common questions about Agent Bricks, the Azure Databricks agent developer platform. For an overview of the platform, see [What is Agent Bricks?](<concepts/_index.md>).

**What is Agent Bricks?**

Agent Bricks is the Azure Databricks agent developer platform. It provides the infrastructure that custom agents need in production: governed access to models, MCP servers, and skills through Unity Gateway, an agent server and Agent Runtime to deploy and serve agents, managed memory and sessions, tools and MCP servers, MLflow tracing and evaluation, and governance through Unity Catalog.

**Who is Agent Bricks for?**

Agent Bricks is for developers who build custom agents in code, from a single agent to many agents that serve production traffic. To build agents without writing code, use [Genie Agents](<../11_Genie/genie_agents.md>).

**How is Agent Bricks different from Genie Agents?**

Genie Agents is a low-code way to build agents that answer questions over your tables and documents. Agent Bricks is a platform for writing and deploying your own agent code. A custom agent built on Agent Bricks can call Genie Agents as tools.

**How is Agent Bricks different from Genie One?**

Genie One is the experience for business users to work with data and AI without code. Agent Bricks is for developers who build custom agents. A custom agent can call Genie One as a tool.

**How is Agent Bricks different from Omnigent?**

Omnigent is a meta-harness that composes and coordinates multiple agents, such as coding agents. Agent Bricks provides the infrastructure to deploy and run custom agents. You can use Omnigent to develop custom agents that run on Agent Bricks.

**What happened to Knowledge Assistant and Supervisor Agent?**

Knowledge Assistant and Supervisor Agent are legacy offerings. For new low-code agents, use Genie Agents. For agents written in code, use the Agent Bricks CLI. See [Legacy agent offerings](<legacy.md>).

**Which frameworks and models does Agent Bricks support?**

Agent Bricks works with any framework or harness. The [Agent Bricks CLI](<agent_bricks_cli/_index.md>) includes templates for LangGraph and the OpenAI Agents SDK. Agents can use frontier and open models through [Unity Gateway](<../12_Unity_Gateway/unity_gateway.md>), which lets you switch models without changing agent code.

**Where do agents built with Agent Bricks run?**

Agents run on [Agent Runtime](<agent_runtime.md>), which runs the agent server on Databricks Apps. The agent server, [`DurableAgentServer`](<agent_server/_index.md>), serves the agent through the invocation API and recovers runs that a crash or restart interrupts. See [Deploy agents on Azure Databricks](<deploy.md>).

**How do I get started with Agent Bricks?**

Install the Agent Bricks CLI with `pip install databricks-agentbricks`. Then run `agentbricks init` to create a project, `agentbricks dev` to run the agent locally, and `agentbricks deploy` to deploy it. See [Agent Bricks CLI](<agent_bricks_cli/_index.md>).

**Can I use Agent Bricks with an agent that I already built?**

Yes. For agents built with LangGraph or the OpenAI Agents SDK, run `agentbricks init --existing` in the project directory. The CLI prepares migration instructions that a coding agent follows to convert the project. See [Bring an existing agent](<agent_bricks_cli/_index.md>).

**How do I query an agent built with Agent Bricks?**

Send requests to the invocation API at `/api/invocations`, with the Agent Bricks CLI, the REST API, or Python. See [Query agents deployed on Azure Databricks](<query_llms/_index.md>).

**How does Agent Bricks govern what agents can do?**

Unity Catalog governs the data, tools, models, and agents that your agents use. Unity Gateway governs access to models, MCP servers, and skills, and applies guardrails, rate limits, and usage tracking to the calls that agents make to them. Tools can run with the permissions of the app's service principal or of the user who sent the request. See [Request-user authorization](<agent_server/_index.md>).
