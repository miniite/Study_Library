---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/score_foundation_models/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use foundation models - Requirements

[← Query options](<01_Query_options.md>) · [Install packages →](<03_Install_packages.md>) · section 2/6 of [Use foundation models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn which options are available to write query requests for supported foundation model types and how to send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A [model serving endpoint](<../create_foundation_model_endpoints/_index.md>).
- A Databricks workspace in a supported region.
  - [Foundation Model APIs regions](<../../15_Machine_learning/model_serving_limits.md#regions>)
  - [External models regions](<../../15_Machine_learning/model_serving_limits.md#regions>)
- To send a scoring request through the OpenAI client, REST API or MLflow Deployment SDK, you must have a Databricks API token.

Important

As a security best practice for production scenarios, Databricks recommends that you use [machine-to-machine OAuth tokens](<../../23_Developers/oauth_m2m/_index.md>) for authentication during production.

For testing and development, Databricks recommends using a personal access token belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).
