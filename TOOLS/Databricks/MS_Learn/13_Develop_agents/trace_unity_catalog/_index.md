---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/trace_unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store OpenTelemetry traces in Unity Catalog

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Store and manage OpenTelemetry traces in Unity Catalog tables for scalable trace data storage and querying.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends storing MLflow traces in Unity Catalog tables for new and production workloads. Traces are stored in OpenTelemetry (OTel) format and bound to an MLflow experiment, which remains the UI entry point for viewing them. Storing traces in Unity Catalog provides the following benefits:

- Store large volumes of traces in Delta tables for long-term retention and analysis, with no per-experiment trace limit.
- Access control is managed through Unity Catalog schema and table permissions rather than experiment-level ACLs. Users with access to the Unity Catalog tables can view all traces stored in those tables, regardless of which experiment the traces belong to.
- Traces are stored as SQL-native Delta tables, so they plug into the entire Lakehouse: query them with SQL through a Databricks SQL warehouse, build AI/BI dashboards, ask questions in natural language with Genie Code, drive alerts and Lakeflow pipelines, and process them with Spark and the rest of the Lakehouse ecosystem — not just run ad-hoc analytics and reports.
- OTel format ensures compatibility with other OpenTelemetry clients and tools.

The following table compares Unity Catalog storage with experiment storage:

| Capability | Traces stored in Unity Catalog | Traces stored in an experiment |
| --- | --- | --- |
| Storage limit | Unlimited | 100,000 traces per experiment |
| Query options | MLflow UI and Python SDK, plus SQL, Genie Code, AI/BI dashboards, and any Spark-based tool | MLflow UI and Python SDK |
| Governance | Unity Catalog schema and table permissions | Experiment-level access controls |
| OpenTelemetry compatibility | Traces stored in OTel format, compatible with other OTel clients and tools | Not supported |

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Setup: Create an experiment with a Unity Catalog trace location](<02_Setup_Create_an_experiment_with_a.md>)
3. [Log traces to the Unity Catalog tables](<03_Log_traces_to_the_Unity_Catalog_ta.md>)
4. [View traces in the UI](<04_View_traces_in_the_UI.md>)
5. [Limitations](<05_Limitations.md>)
