---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/trace_unity_catalog/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store OpenTelemetry traces in Unity Catalog - Limitations

[← View traces in the UI](<04_View_traces_in_the_UI.md>) · [overview ↑](<_index.md>) · section 5/5 of [Store OpenTelemetry traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Store and manage OpenTelemetry traces in Unity Catalog tables for scalable trace data storage and querying.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Trace ingestion is initially limited to 200 traces per second per workspace and 100 MB per second per table. Contact your Databricks account team if you need higher limits.
- An experiment can only be bound to a Unity Catalog trace location at experiment creation time.
- Traces stored in Unity Catalog are not supported with [Knowledge Assistant](<../knowledge_assistant/_index.md>) or [Supervisor Agent](<../multi_agent_supervisor/_index.md>).
- Deleting individual traces is not supported for traces stored in Unity Catalog. To remove traces, you must delete rows directly from the underlying Unity Catalog tables using SQL. This differs from experiment traces, which can be deleted using the MLflow UI or API.
- Traces cannot yet be written to a [default storage](<../../25_Administration/default_storage.md>) catalog.
- Traces cannot yet be written to storage protected by Private Link.
- Enabling tracing on a serving endpoint may reduce serving throughput.
- Traces larger than 25 MB are not accessible from the MLflow UI or the MLflow Python SDK. To access these traces, query the underlying Unity Catalog tables directly using SQL.

## Additional resources

- [Observe and find issues](<../observe_with_traces.md>)
- [Search for traces by OTel span attributes](<../manual_tracing/_index.md>) - Search for third-party OTel traces stored in Unity Catalog by span attributes.
- [Migrate existing traces to Unity Catalog](<../migrate_to_uc/_index.md>) - Migrate traces from the older schema-linked format to the table-prefix format.
- [Migrate existing traces to Unity Catalog](<../migrate_to_uc/_index.md>) - Migrate existing traces to Unity Catalog from experiments that do not use Unity Catalog storage.

**Next step:** [Govern and redact traces in Unity Catalog](<../govern_redact/_index.md>)
