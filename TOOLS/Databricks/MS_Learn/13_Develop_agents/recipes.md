---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/recipes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent observability recipes

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/)

<!-- explainer:start -->
> **From Microsoft Learn** - Hands-on, end-to-end recipes for observing, evaluating, and improving GenAI agents on Databricks with MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

End-to-end recipes for common agent observability and quality tasks — connect your coding agent, then evaluate and improve it.

## Connect your coding agent

Give your coding agent knowledge of MLflow's APIs and live access to your traces, so it writes accurate instrumentation and answers questions about your agent from your IDE.

| Topic | Description |
| --- | --- |
| [Set up a coding agent](<set_up_coding_agent.md>) | Install the MLflow skills so Claude Code, Cursor, VS Code, or OpenCode generate accurate tracing and evaluation code. |
| [Set up the MLflow MCP server](<set_up_mcp_server.md>) | Configure the MLflow MCP server so your coding agent can reach your traces and experiments. |
| [Query traces from a coding agent](<mlflow_mcp.md>) | Use the MLflow MCP server to search, inspect, and annotate traces without leaving your IDE. |

## Evaluate and improve

Score your agent against your own criteria, from a quick end-to-end walkthrough to purpose-built LLM judges.

| Topic | Description |
| --- | --- |
| [Evaluate and improve an agent](<evaluate_app/_index.md>) | Run `mlflow.genai.evaluate()` on an evaluation dataset to score an agent end to end and compare versions. |
| [Create a guidelines LLM judge](<guidelines/_index.md>) | Turn pass/fail natural-language criteria into a scorer — no evaluation code required. |
| [Create a custom judge](<create_custom_judge/_index.md>) | Build a purpose-built judge with `make_judge()`, including trace-based judges that analyze execution. |
