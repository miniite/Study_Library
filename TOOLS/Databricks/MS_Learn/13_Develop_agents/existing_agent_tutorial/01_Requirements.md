---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Requirements

[← overview](<_index.md>) · [Step 2: Create a session store and a memory store →](<02_Step_2_Create_a_session_store_and.md>) · section 1/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- An existing agent written in Python 3.10 or above. The framework-specific steps cover the OpenAI Agents SDK and LangGraph. The steps for other frameworks call the AgentKit SDK directly.
- Azure Databricks authentication. The AgentKit SDK uses the default authentication of the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>). For local development, run `databricks auth login --host <workspace-url>`, or set the `DATABRICKS_HOST` and `DATABRICKS_TOKEN` environment variables.
- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install), to check the status of memory pipeline runs.
- To create a memory pipeline, permission to query the model that the pipeline uses, and the other access listed in the memory pipeline [requirements](<../memory_pipelines/01_Requirements_How_memory_pipelines.md#requirements>).

## Step 1: Install the AgentKit SDK and the Agent Bricks CLI

The `databricks-agentbricks` package contains the following:

- The AgentKit SDK (`databricks_agentkit`), the Python client for session and memory stores.
- The Agent Bricks CLI (`agentbricks`).
- Adapters for the OpenAI Agents SDK and LangGraph that connect the session and memory stores to each framework's existing session and tool interfaces. The adapters use the framework packages that your agent already has installed.

Install version 0.5.0 or above into your agent's environment:

```bash
pip install --upgrade "databricks-agentbricks>=0.5.0"
```
