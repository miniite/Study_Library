---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/retired_models_policy/01_Model_lifecycle_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI models maintenance policy - Model lifecycle policy

[← overview](<_index.md>) · [Deprecated and retired models →](<02_Deprecated_and_retired_models.md>) · section 1/2 of [AI models maintenance policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about the Databricks model deprecation and retirement policy for Foundation Model APIs and Batch Inference with ai\_query offerings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following section summarizes the model lifecycle policy. See [Deprecated models](#retired) for a list of deprecated models and retirement dates.

Many factors are considered when determining the retirement timeline, including model popularity, suitable replacement model, and amount of production usage. Databricks announces retirement dates for models when they are deprecated, following the notification timelines outlined below.

### Foundation Model APIs

The following table summarizes the model lifecycle policy for Foundation Model APIs products: pay-per-token, provisioned throughput, and `ai_query` (batch inference).

| Legacy | Deprecation notification and transition to retirement | On the retirement date |
| --- | --- | --- |
| Databricks takes the following steps to inform customers that a model is marked legacy:   - In the Databricks UI, the model is marked as legacy. - The applicable documentation indicates that the model is legacy.   When a model is marked **legacy**:   - The model continues to be available **only for workspaces with existing workloads that use this model**. - The legacy model is not accessible from workspaces that were not actively using it before being marked legacy. - Customers with existing workloads should evaluate newer models and consider migrating their workloads. | Databricks takes the following steps to notify customers about a model **deprecation**:   - In the Databricks UI, a warning message indicates that the model is deprecated. - The applicable documentation contains a notice that indicates the model is deprecated, along with a retirement date.   When a model is deprecated, Databricks announces a retirement date **30 days or 90 days** in the future. During this transition period:   - Customers with existing workloads should migrate to the recommended replacement model or sunset affected workloads. | The model is no longer available for use and is removed from the product. Any existing workloads using the model stop working. Applicable documentation is updated to indicate that the model is no longer available, and recommends use of a replacement model. |

### Partner model retirement policy

Partner models are models that third-party partners — specifically OpenAI, Anthropic, and Google — provide through Foundation Model APIs. For these partner models, Databricks generally follows the same deprecation timelines and policies described above.

However, partners might provide retirement dates shorter than the one-month transition period that Databricks publishes. In these cases, Databricks attempts to bridge the gap by temporarily redirecting models to a similar version, so customers receive the full transition time.

For example, if a partner model retirement is announced with two weeks' lead time instead of one month, Databricks redirects the model for an additional two weeks to prevent immediate breakage and allow time for migration. Queries fail at the end of the full one-month period.

Note

This redirection can only occur if the replacement model has the same price and is backwards compatible. The replacement model is usually an incremental model version, like 3.0 versus 3.1.
