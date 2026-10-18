---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/bedrock"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Amazon Bedrock with MLflow

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Amazon Bedrock
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow supports automatic tracing for Amazon Bedrock, a fully managed service on AWS that provides high-performing
foundations from leading AI provides such as Anthropic, Cohere, Meta, Mistral AI, and more. By enabling auto tracing
for Amazon Bedrock by calling the [`mlflow.bedrock.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.bedrock.html#mlflow.bedrock.autolog) function, MLflow will capture traces for LLM invocation
and log them to the active MLflow Experiment.

![Bedrock DIY Agent Tracing](<../../_media/bedrock_tracing_agent_3d4f85_0b783d.png>)

MLflow trace automatically captures the following information about Amazon Bedrock calls:

- Prompts and completion responses
- Latencies
- Model name
- Additional metadata such as temperature, max\_tokens, if specified.
- Function calling if returned in the response
- Any exception if raised

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call `mlflow.bedrock.autolog()` to enable automatic tracing for this integration.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Basic Example](<02_Basic_Example.md>)
3. [Streaming](<03_Streaming.md>)
4. [Function Calling Agent](<04_Function_Calling_Agent.md>)
