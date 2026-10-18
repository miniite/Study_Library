---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/bedrock/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Amazon Bedrock with MLflow - Prerequisites

[← overview](<_index.md>) · [Basic Example →](<02_Basic_Example.md>) · section 1/4 of [Tracing Amazon Bedrock with MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Tracing Amazon Bedrock
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use MLflow Tracing with Amazon Bedrock, you need to install MLflow and the AWS SDK for Python (Boto3).

### Development

For development environments, install the full MLflow package with Databricks extras and `boto3`:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" boto3
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing` and `boto3`:

```bash
pip install --upgrade mlflow-tracing boto3
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is highly recommended for the best tracing experience with Amazon Bedrock.

Before running the examples below, you'll need to configure your environment:

**For users outside Databricks notebooks**: Set your Databricks environment variables:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-personal-access-token"
```

**For users inside Databricks notebooks**: These credentials are automatically set for you.

**AWS Credentials**: Ensure your AWS credentials for Bedrock access are configured. For production use, consider using IAM roles, AWS Secrets Manager, or [Databricks secrets](<../integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of environment variables (e.g., using AWS CLI, IAM roles, or environment variables).

## Supported APIs

MLflow supports automatic tracing for the following Amazon Bedrock APIs:

- [converse](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime/client/converse.html)
- [converse\_stream](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime/client/converse_stream.html)
- [invoke\_model](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime/client/invoke_model.html)
- [invoke\_model\_with\_response\_stream](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime/client/invoke_model_with_response_stream.html)
