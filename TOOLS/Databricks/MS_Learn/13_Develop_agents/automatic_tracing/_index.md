---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/automatic_tracing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic tracing and integrations

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing)

<!-- explainer:start -->
> **From Microsoft Learn** - Add one line of code to automatically trace any of 30+ GenAI frameworks. Learn mlflow.\.autolog() and browse the full integration reference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

One call — `mlflow.<framework>.autolog()` — enables tracing for any of 30+ supported frameworks and LLM providers. It patches the library at import time so every LLM invocation, tool call, and agent step is captured as a span with no additional instrumentation.

## Sections (read in order)

1. [Enable automatic tracing + Quickstart examples](<01_Enable_automatic_tracing_Quickstar.md>)
2. [All integrations](<02_All_integrations.md>)
