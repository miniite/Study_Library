---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/trace_unity_catalog/04_View_traces_in_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store OpenTelemetry traces in Unity Catalog - View traces in the UI

[← Log traces to the Unity Catalog tables](<03_Log_traces_to_the_Unity_Catalog_ta.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Store OpenTelemetry traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Store and manage OpenTelemetry traces in Unity Catalog tables for scalable trace data storage and querying.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

View traces stored in OTel format the same way you view other traces:

1. In your Workspace, go to **Experiments**.
2. Find the experiment where your traces are logged. For example, the experiment set by `mlflow.set_experiment("/Shared/my-genai-app-traces")`.
3. Click the **Traces** tab to see a list of all traces logged to that experiment.

   
4. If you [stored your traces in a Unity Catalog table](<_index.md>), Azure Databricks retrieves traces using an [SQL warehouse](<../../18_Compute/sql_warehouse.md>). Select a SQL warehouse from the drop-down menu.

For more information on using the UI to search for traces, see [View traces in the Databricks MLflow UI](<../ui_traces/_index.md>).

## Experiment storage (fallback)

Unity Catalog is the recommended store. When no Unity Catalog trace location is configured, MLflow falls back to the experiment's managed backend. This backend caps storage at 100,000 traces per experiment and might not be compatible with the latest MLflow features. Regardless of backend, a trace always belongs to an MLflow experiment, which is the UI entry point for viewing traces.
