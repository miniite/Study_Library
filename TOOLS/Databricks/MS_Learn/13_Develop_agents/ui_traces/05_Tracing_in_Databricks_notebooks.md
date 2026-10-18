---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ui_traces/05_Tracing_in_Databricks_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View traces in the Databricks MLflow UI - Tracing in Databricks notebooks

[← Common debugging scenarios](<04_Common_debugging_scenarios.md>) · [overview ↑](<_index.md>) · section 5/5 of [View traces in the Databricks MLflow UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to view, debug, and observe your application traces within the Databricks MLflow UI and notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow Tracing displays traces directly in Databricks notebooks, as part of your development and experimentation workflow.

Note

The MLflow Tracing Databricks Notebook integration is available in MLflow 2.20 and above.



When you work in a Databricks notebook and your MLflow Tracking URI is set to `"databricks"` (often the default, or set with [`mlflow.set_tracking_uri("databricks")`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=set_tracking#mlflow.set_tracking_uri)), the trace UI can display automatically in a cell's output.

This happens when:

1. A cell's code generates a trace (for example, by calling a function decorated with `@mlflow.trace` or an [auto-instrumented library call](<../automatic_tracing/_index.md>)).
2. You call [`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=get_trace#mlflow.get_trace) and display the result.
3. An [`mlflow.entities.Trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace) object (for example, from [`mlflow.get_trace()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_trace)) is the last expression in a cell or is passed to `display()`.

The in-notebook view provides the same trace exploration capabilities as the main MLflow Experiments UI, so you can iterate without switching context.

### Control notebook display

To enable or disable the automatic display of traces in notebook cell outputs, run: [`mlflow.tracing.disable_notebook_display()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html?highlight=disable_notebook_disp#mlflow.tracing.enable) or [`mlflow.tracing.enable_notebook_display()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html?highlight=disable_notebook_disp#mlflow.tracing.enable_notebook_display)

## Limitations

- The trace list returns at most 1,000 traces. Filters and trace ID search apply only to this set, not the full experiment, so older traces in large experiments might not appear. To find an older trace, narrow the time range to include it.
- Experiments not in Unity Catalog are capped at 100,000 traces. For scalable, governed storage with no trace limit, Databricks recommends [storing traces in Unity Catalog](<../trace_unity_catalog/_index.md>). To move existing experiment traces, [migrate to traces in Unity Catalog](<../migrate_to_uc/_index.md>).

## Additional resources

- [Build a custom trace view](<../custom_trace_view.md>) - Create a personalized, reusable trace layout using natural language
- [Query and search traces](<../query_via_sdk/_index.md>) - Programmatically search and analyze traces for custom workflows
- [Build evaluation datasets](<../build_eval_dataset/_index.md>) - Select and convert traces into test data for systematic evaluation and quality improvement

**Next step:** [Detect and monitor issues across MLflow traces](<../analyze_traces.md>)
