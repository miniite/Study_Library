---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated) - Requirements

[← overview](<_index.md>) · [Step 2: Add hosted tools to run the agent loop →](<02_Step_2_Add_hosted_tools_to_run_the.md>) · section 1/8 of [Supervisor API (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>) enabled for your account. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
  - Because the Supervisor API runs through Unity Gateway, AI Gateway features such as [inference tables](<../../12_Unity_Gateway/inference_tables.md>), rate limits, and fallbacks apply. Usage tracking is not supported in this beta.
- [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>) enabled for your account. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
  - Stores traces from the Supervisor API agent loop in Unity Catalog tables.
- A Azure Databricks workspace in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- Unity Catalog enabled for your workspace. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
- The tools you pass ([Genie Agents](<../../11_Genie/genie_agents.md>), [Unity Catalog functions](<../create_custom_tool/_index.md>), [MCP servers](<../../12_Unity_Gateway/register_mcp_service.md>), [knowledge assistants](<../knowledge_assistant/_index.md>), [Apps](<../../19_Apps/databricks_apps.md>)) must already be configured and accessible.
- The `databricks-openai` package installed: `pip install databricks-openai`

## Step 1: Create a single-turn LLM call

Start with a basic call with no tools. The `DatabricksOpenAI` client automatically configures the base URL and authentication for your workspace:

```python
from databricks_openai import DatabricksOpenAI

client = DatabricksOpenAI(use_ai_gateway=True)

response = client.responses.create(
  model="databricks-claude-sonnet-4-5",
  input=[{"type": "message", "role": "user", "content": "Tell me about Databricks"}],
  stream=False
)

print(response.output_text)
```
