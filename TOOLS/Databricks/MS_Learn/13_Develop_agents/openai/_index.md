---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/openai"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing OpenAI

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing OpenAI
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->



[MLflow Tracing](<../overview.md>) provides automatic tracing capability for OpenAI. By enabling auto tracing
for OpenAI by calling the [`mlflow.openai.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.openai.html#mlflow.openai.autolog) function, MLflow will capture traces for LLM invocation and log them to the active MLflow Experiment.

MLflow trace automatically captures the following information about OpenAI calls:

- Prompts and completion responses
- Latencies
- Model name
- Additional metadata such as `temperature`, `max_tokens`, if specified.
- Function calling if returned in the response
- Any exception if raised

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Basic Example](<02_Basic_Example.md>)
3. [Streaming](<03_Streaming.md>)
4. [Async](<04_Async.md>)
5. [Function Calling](<05_Function_Calling.md>)
