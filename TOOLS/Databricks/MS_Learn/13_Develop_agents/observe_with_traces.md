---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/observe_with_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observe and find issues

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/)

<!-- explainer:start -->
> **From Microsoft Learn** - Observe your agent in the MLflow UI: open your experiment, ask for traces in plain English, inspect a trace end to end, and add feedback — then go deeper with issue detection, Genie Code, and programmatic access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Using a coding agent? Paste this prompt:

```
Read the documentation at https://docs.databricks.com/aws/en/mlflow3/genai/tracing/observe-with-traces and help me query and analyze my agent's traces to find quality issues.
```

Optionally, install [mlflow/skills](https://github.com/mlflow/skills) for a deeper integration with MLflow.

Once your agent is instrumented, its traces are where you see what happened and find where things went wrong. Start in the MLflow UI: open your experiment and click the **Traces** tab.

Here is a quick tour of what you can do from there:

1. **Ask in plain English.** Click the sparkle (**Filter with AI**) in the **Search** box and describe the traces you want — for example, *"Find traces that call the get\_weather tool."* MLflow turns your description into a filter over the trace list.
2. **Open a trace** to inspect its details end to end: the span tree, and each step's inputs, outputs, timing, and errors.
3. **Analyze the trace.** Click **Analyze trace** in the trace panel to have MLflow analyze the trace for issues.
4. **Add feedback.** Click **Assess** and record a rating or note on the trace (or an expectation — the correct answer).



## Next steps

- [View traces in the Databricks MLflow UI](<ui_traces/_index.md>) — Everything the trace UI can do: search, filter, columns, and the trace detail view.
- [Detect and monitor issues across MLflow traces](<analyze_traces.md>) — Detect recurring issues across traces, fix them, and monitor the results.
- [Collect feedback and build datasets](<human_feedback.md>) — Collect feedback and build evaluation datasets.
