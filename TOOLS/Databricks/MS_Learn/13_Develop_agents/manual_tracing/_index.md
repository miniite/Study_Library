---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing)

<!-- explainer:start -->
> **From Microsoft Learn** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Automatic tracing](<../automatic_tracing/_index.md>) instruments 30+ frameworks with a single call. Use manual tracing when you need to instrument code that autolog doesn't cover — custom agent logic, proprietary frameworks, or any execution path you want to observe precisely. The same APIs work whether your agent runs on Databricks or on external infrastructure.

## Sections (read in order)

1. [Which method?](<01_Which_method.md>)
2. [The `@mlflow.trace` decorator](<02_The_mlflow_trace_decorator.md>)
3. [The `mlflow.start_span()` context manager](<03_The_mlflow_start_span_context_mana.md>)
4. [Node.js / TypeScript](<04_Node_js_TypeScript.md>)
5. [Combine automatic and manual tracing](<05_Combine_automatic_and_manual_traci.md>)
6. [Advanced: low-level client API](<06_Advanced_low_level_client_API.md>)
7. [Custom OpenTelemetry instrumentation](<07_Custom_OpenTelemetry_instrumentati.md>)
8. [Trace data model reference](<08_Trace_data_model_reference.md>)
9. [Additional resources](<09_Additional_resources.md>)
