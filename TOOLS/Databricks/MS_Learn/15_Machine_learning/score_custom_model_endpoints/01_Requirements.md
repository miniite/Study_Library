---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/score_custom_model_endpoints/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query serving endpoints for custom models - Requirements

[← overview](<_index.md>) · [Querying methods and examples →](<02_Querying_methods_and_examples.md>) · section 1/3 of [Query serving endpoints for custom models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to format scoring requests for a served custom model and how to send those requests to the endpoint that serves your model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A [model serving endpoint](<../create_manage_serving_endpoints/_index.md>).
- For the MLflow Deployment SDK, MLflow 2.9 or above is required.
- [Scoring request in an accepted format](#formats).
- To send a scoring request through the REST API or MLflow Deployment SDK, you must have a Databricks API token.

Important

As a security best practice for production scenarios, Databricks recommends that you use [machine-to-machine OAuth tokens](<../../23_Developers/oauth_m2m/_index.md>) for authentication during production.

For testing and development, Databricks recommends using a personal access token belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).
