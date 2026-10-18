---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_webhooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry webhooks

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Workspace Model Registry webhooks in Azure Databricks. Listen for Model Registry events so your integrations can automatically trigger actions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Webhooks enable you to listen for Workspace Model Registry events so your integrations can automatically trigger actions. You can use webhooks to automate and integrate your machine learning pipeline with existing CI/CD tools and workflows. For example, you can trigger CI builds when a new model version is created or notify your team members through Slack each time a model transition to production is requested.

Webhooks are available through the [Databricks REST API](https://docs.databricks.com/api/workspace/experiments) or the Python client `databricks-registry-webhooks` on [PyPI](https://pypi.org/project/databricks-registry-webhooks/).

Note

Webhooks are not available when you use [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>). For an alternative, see [Can I use stage transition requests or trigger webhooks on events?](<../upgrade_workflows.md#manual-approval>). Sending webhooks to private endpoints (endpoints that are not accessible from the public internet) is not supported.

## Sections (read in order)

1. [Webhook events](<01_Webhook_events.md>)
2. [Types of webhooks](<02_Types_of_webhooks.md>)
3. [Webhook payload](<03_Webhook_payload.md>)
4. [Security](<04_Security.md>)
5. [Examples](<05_Examples.md>)
