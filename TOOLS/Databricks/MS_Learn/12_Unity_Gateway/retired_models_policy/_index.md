---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/retired_models_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI models maintenance policy

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the Databricks model deprecation and retirement policy for Foundation Model APIs and Batch Inference with ai\_query offerings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the model maintenance policy for the [Foundation Model APIs pay-per-token](<../foundation_model_apis.md#token-foundation-apis>), [Foundation Model APIs provisioned throughput](<../foundation_model_apis.md#throughput>), and [Batch Inference with `ai_query`](<../../13_Develop_agents/ai_query/02_Supported_models.md#supported-models>) offerings.

To continue supporting the most state-of-the-art models, Databricks manages models through a lifecycle that progresses from legacy status to deprecation to eventual retirement.

- **Legacy**: When a model is marked legacy, it is no longer recommended for new workloads, but remains available in workspaces with existing usage of the model. Workspaces that are not using the model when it enters legacy status no longer have access to the model. Customers using such a model should evaluate newer models and consider migration.
- **Deprecation**: When a model is deprecated, a retirement date of 30 days or 90 days in the future is announced. It is not recommended for new workloads, but remains available in workspaces with existing usage of the model. Workspaces that are not using the model at the time of deprecation do not have access to the model. Customers using such a model should evaluate newer models and plan to migrate their workloads before the retirement date.
- **Retirement**: When a model is retired, it is no longer accessible and support for the model is fully discontinued. Any workload using the model no longer works.

## Sections (read in order)

1. [Model lifecycle policy](<01_Model_lifecycle_policy.md>)
2. [Deprecated and retired models](<02_Deprecated_and_retired_models.md>)
