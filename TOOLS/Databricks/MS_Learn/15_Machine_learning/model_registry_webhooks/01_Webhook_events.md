---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_webhooks/01_Webhook_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry webhooks - Webhook events

[← overview](<_index.md>) · [Types of webhooks →](<02_Types_of_webhooks.md>) · section 1/5 of [Workspace Model Registry webhooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about Workspace Model Registry webhooks in Azure Databricks. Listen for Model Registry events so your integrations can automatically trigger actions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can specify a webhook to trigger upon one or more of these events:

- **MODEL\_VERSION\_CREATED**: A new model version was created for the associated model.
- **MODEL\_VERSION\_TRANSITIONED\_STAGE**: A model version's stage was changed.
- **TRANSITION\_REQUEST\_CREATED**: A user requested a model version's stage be transitioned.
- **COMMENT\_CREATED**: A user wrote a comment on a registered model.
- **REGISTERED\_MODEL\_CREATED**: A new registered model was created. This event type can only be specified for a registry-wide webhook, which can be created by not specifying a model name in the create request.
- **MODEL\_VERSION\_TAG\_SET**: A user set a tag on the model version.
- **MODEL\_VERSION\_TRANSITIONED\_TO\_STAGING**: A model version was transitioned to staging.
- **MODEL\_VERSION\_TRANSITIONED\_TO\_PRODUCTION**: A model version was transitioned to production.
- **MODEL\_VERSION\_TRANSITIONED\_TO\_ARCHIVED**: A model version was archived.
- **TRANSITION\_REQUEST\_TO\_STAGING\_CREATED**: A user requested a model version be transitioned to staging.
- **TRANSITION\_REQUEST\_TO\_PRODUCTION\_CREATED**: A user requested a model version be transitioned to production.
- **TRANSITION\_REQUEST\_TO\_ARCHIVED\_CREATED**: A user requested a model version be archived.
