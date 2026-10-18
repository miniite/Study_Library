---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/openai/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing OpenAI - Prerequisites

[← overview](<_index.md>) · [Basic Example →](<02_Basic_Example.md>) · section 1/5 of [Tracing OpenAI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Tracing OpenAI
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use MLflow Tracing with OpenAI, you need to install MLflow and the OpenAI SDK.

### Development

For development environments, install the full MLflow package with Databricks extras and `openai`:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" openai
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing` and `openai`:

```bash
pip install --upgrade mlflow-tracing openai
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is highly recommended for the best tracing experience with OpenAI.

Before running the examples, you'll need to configure your environment:

**For users outside Databricks notebooks**: Set your Databricks environment variables:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-personal-access-token"
```

**For users inside Databricks notebooks**: These credentials are automatically set for you.

**API Keys**: Ensure your OpenAI API key is configured. For production environments, use [AI Gateway or Databricks secrets](<../integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.:

```bash
export OPENAI_API_KEY="your-openai-api-key"
```

## Supported APIs

MLflow supports automatic tracing for the following OpenAI APIs:

| Chat Completion | Embeddings | Function Calling | Structured Outputs | Streaming | Async | Image | Audio |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ✅ | ✅ | ✅ | ✅ (\*1) | ✅ (\*2) | ✅ (\*1) |  |  |

(\*1) Streaming support was added in MLflow 2.15.0.

(\*2) Async and structured output supported were added in MLflow 2.21.0.

To request support for additional APIs, please open a [feature request](https://github.com/mlflow/mlflow/issues) on GitHub.
