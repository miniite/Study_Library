---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/01_Which_method"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - Which method?

[← overview](<_index.md>) · [The `@mlflow.trace` decorator →](<02_The_mlflow_trace_decorator.md>) · section 1/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Method | Use when | Auto parent-child | Exception handling |
| --- | --- | --- | --- |
| [`@mlflow.trace` decorator](#decorator) | Tracing an entire Python function | Yes | Automatic |
| [`mlflow.start_span()` context manager](#context-manager) | Tracing a code block within a function | Yes | Automatic |
| [Node.js `mlflow.trace()` wrapper](#nodejs) | Tracing TypeScript or JavaScript functions | Yes | Automatic |
| [Low-level `MlflowClient` API](#low-level) | Custom trace IDs, integration with an external observability system | No — manual | Manual |

## Prerequisites

### Python

```python
%pip install --upgrade "mlflow[databricks]>=3.1.0"
dbutils.library.restartPython()
```

### Node.js

```bash
npm install mlflow-tracing
```

Requires Node.js 14 or later. For automatic OpenAI tracing, also install:

```bash
npm install mlflow-openai
```
