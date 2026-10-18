---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_observability_and_quality"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/agent-observability-and-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is agent observability and quality?

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/agent-observability-and-quality)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the agent observability and quality loop on Databricks: find issues, curate datasets, score, fix, evaluate, and monitor your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/agent-observability-and-quality](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/agent-observability-and-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

To configure tracing with Claude Code, Codex, or OpenCode, run the MLflow setup wizard from your application's repository:

```bash
curl -LsSf https://mlflow.org/wizard/setup.sh | sh
```

The wizard connects to an MLflow experiment and launches your coding agent to instrument the application and verify a trace. See [Set up a coding agent](<set_up_coding_agent.md>). For live access to traces and experiments from your coding agent, see [Set up the MLflow MCP server](<set_up_mcp_server.md>).

Agent observability and quality is the practice of measuring, debugging, and improving your AI agent from your first trace through production. On Databricks, you do this with **MLflow**. MLflow on Databricks **is** MLflow — the same open source product, just managed and integrated with the Databricks platform, so your traces, evaluations, and prompts live in Unity Catalog alongside the rest of your data.

## Start with traces

**Agent tracing captures a complete record of every agent execution.** A trace includes the initial input and final output, plus every intermediate step — such as model calls, tool calls, and retrieval — with the inputs, outputs, latency, token usage, and cost for each step.

Tracing is the foundation for agent observability and quality. It lets you analyze how people use your agent and where it spends time and money. More importantly, it gives you the evidence required to improve an agent. With only an input and final response, you cannot tell which intermediate decision caused a failure. With traces, you can inspect every step, diagnose the problem, collect feedback in context, and turn representative failures into evaluation and golden datasets.

You use traces to:

- Analyze agent usage, latency, token consumption, and cost.
- Debug failures across model calls, retrieval, and tool use.
- Collect human feedback in the context of the execution being reviewed.
- Build evaluation and golden datasets from representative production failures.
- Run evaluations and monitor quality in production.

## The quality loop

Improving an agent isn't a one-time step — it's a loop you run continuously. Each pass fixes one issue and surfaces the next.

![The agent quality loop: trace, find an issue, collect feedback and curate a dataset, write a scorer, fix the agent, evaluate, and monitor production — which surfaces the next issue.](<../_media/quality_loop_772ba2_a8fa4a.svg>)

1. **Trace your agent.** Instrument your agent so every execution is captured as a trace — the evidence every later step depends on.
2. **Find an issue.** Spot a failure in your development traces, or catch a regression in production.
3. **Collect feedback and curate a dataset.** Review the failing traces with developers, domain experts, or users. Record feedback on the trace so it stays connected to the execution being reviewed, then turn representative failures and known-good examples into an evaluation or golden dataset.
4. **Write a scorer.** Define a scorer (an LLM judge or code-based check) that catches the issue automatically.
5. **Fix the agent.** Iterate on your prompt or agent to address the root cause.
6. **Evaluate the fix.** Re-run evaluation against your dataset to confirm the fix — and that you didn't break anything else.
7. **Monitor production.** Run your scorers against live traffic so the issue doesn't recur — which surfaces the next one to fix.

## The journey

Start at the top if you're new; jump to a stage if you already know where you are.

| Stage | Description |
| --- | --- |
| [Instrument your agent](<overview.md>) | Add tracing to capture every input, step, and output. Traces are stored in Unity Catalog (recommended) — governed, SQL-queryable, and the data foundation for everything else. |
| [Observe & find agent issues](<observe_with_traces.md>) | Explore traces in the UI and ask questions in natural language with Genie Code — no SQL required. Cluster traces to surface recurring failure modes and find issues faster. |
| [Collect feedback & build datasets](<human_feedback.md>) | Gather developer and expert feedback, and turn failing traces into evaluation datasets. |
| [Evaluate & improve quality](<eval_monitor.md>) | Run evaluations with built-in and custom scorers, then iterate on your prompt and agent to fix what you found. |
| [Monitor in production](<production_monitoring/_index.md>) | Score live traffic continuously to catch regressions and detect new issues before your users do. |

Prefer to work one task at a time? Browse the [agent observability recipes](<recipes.md>) for focused, copy-paste guides — from wiring up a coding agent to building custom LLM judges.

## Next step

Ready to start the loop? [Instrument your agent](<overview.md>) to capture your first traces.
