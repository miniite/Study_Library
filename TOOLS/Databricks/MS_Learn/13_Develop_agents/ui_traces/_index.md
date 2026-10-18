---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ui_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View traces in the Databricks MLflow UI

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to view, debug, and observe your application traces within the Databricks MLflow UI and notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All captured traces are logged to an MLflow Experiment. When `MLFLOW_TRACKING_URI` is set to `databricks`, the managed MLflow Tracking service in your workspace stores and serves them, with no additional hosting to run. Access them through the MLflow UI in your Databricks workspace.

1. **Navigate to your Experiment**: Go to the experiment where your traces are logged. For example, the experiment set by `mlflow.set_experiment("/Shared/my-genai-app-traces")`).
2. **Open the Traces tab**: In the experiment view, click on the **Traces** tab to see a list of all traces logged to that experiment.

   

## Sections (read in order)

1. [Understand the trace list](<01_Understand_the_trace_list.md>)
2. [Search and filter traces](<02_Search_and_filter_traces.md>)
3. [Explore an individual trace](<03_Explore_an_individual_trace.md>)
4. [Common debugging scenarios](<04_Common_debugging_scenarios.md>)
5. [Tracing in Databricks notebooks](<05_Tracing_in_Databricks_notebooks.md>)
