---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/set_up_coding_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-coding-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a coding agent

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-coding-agent)

<!-- explainer:start -->
> **From Microsoft Learn** - Install MLflow skills so coding agents like Claude Code, Cursor, VS Code, and OpenCode understand MLflow tracing and evaluation APIs and generate accurate code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-coding-agent](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-coding-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you use a coding agent such as Claude Code, Cursor, VS Code, or OpenCode, install the MLflow skills so it can work with MLflow effectively. This is a one-time setup that gives your agent knowledge of MLflow's tracing and evaluation APIs.

## Install MLflow skills

Run this command once from your terminal:

```bash
uvx mlflow agent setup
```

This installs MLflow-specific skills for your coding agent. With them, your agent understands MLflow's tracing and evaluation APIs and can generate accurate, copy-paste-ready code for common tasks — adding spans, running evaluations, querying traces — without guessing at the API.

Note

`uvx mlflow agent setup` requires [uv](https://docs.astral.sh/uv/) to be installed. Run `pip install uv` if you don't have it.

## Next steps

- [Set up the MLflow MCP server](<set_up_mcp_server.md>) — Give your coding agent live access to your traces and experiments
- [What is agent observability and quality?](<agent_observability_and_quality.md>) — Quickstart: trace your agent
