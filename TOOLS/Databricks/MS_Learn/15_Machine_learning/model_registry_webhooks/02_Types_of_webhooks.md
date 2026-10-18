---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_webhooks/02_Types_of_webhooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry webhooks - Types of webhooks

[← Webhook events](<01_Webhook_events.md>) · [Webhook payload →](<03_Webhook_payload.md>) · section 2/5 of [Workspace Model Registry webhooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about Workspace Model Registry webhooks in Azure Databricks. Listen for Model Registry events so your integrations can automatically trigger actions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two types of webhooks based on their trigger targets:

- **Webhooks with HTTP endpoints (HTTP registry webhooks)**: Send triggers to an HTTP endpoint.
- **Webhooks with job triggers (job registry webhooks)**: Trigger a job in an Azure Databricks workspace. If IP allowlisting is enabled in the job's workspace, you must allowlist the workspace IPs of the model registry. See [IP allowlisting for job registry webhooks](#ip-allowlisting) for more information.

There are also two types of webhooks based on their scope, with different access control requirements:

- **Model-specific webhooks**: The webhook applies to a specific registered model. You must have CAN MANAGE permissions on the registered model to create, modify, delete, or test model-specific webhooks.
- **Registry-wide webhooks**: The webhook is triggered by events on any registered model in the workspace, including the creation of a new registered model. To create a registry-wide webhook, omit the `model_name` field on creation. You must have workspace admin permissions to create, modify, delete, or test registry-wide webhooks.
