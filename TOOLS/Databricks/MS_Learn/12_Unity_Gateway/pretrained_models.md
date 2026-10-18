---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/pretrained_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/pretrained-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover models in Unity Catalog

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/pretrained-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Access AI or LLM models on Databricks. One-click access from Catalog Explorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/pretrained-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/pretrained-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Azure Databricks includes a selection of high-quality AI and LLM foundation models in Unity Catalog. This article describes how you can use those models and incorporate them into your inference workflows. These models allow you to access state-of-the-art AI capabilities, saving you the time and expense of building your own custom models.

For information about using your own custom models with Unity Catalog, see [Manage model lifecycle in Unity Catalog](<../15_Machine_learning/manage_model_lifecycle/_index.md>).

## Find foundation models in Unity Catalog

In regions that are enabled for Model Serving, Azure Databricks has pre-installed a selection of state-of-the-art foundation models. These models have permissive licenses and have been optimized for serving with [On-demand provisioned throughput Foundation Model APIs](<deploy_prov_throughput_foundation_model_apis.md>). See [Applicable model terms](<acceptable_use_models.md>).

Databricks recommends using the **base** versions of these models for fine-tuning tasks and using the **instruct** versions for deployment and model serving.

These models are available directly from Catalog Explorer, under the catalog `system` in the schema `ai` (`system.ai`).

You can serve these models with a single click and then incorporate the model serving endpoints directly into your batch inference workflows. To serve a model, click the model's name in the Catalog to open the model page and click **Serve this model**. For more information about Model Serving, see [Deploy models using Model Serving](<../15_Machine_learning/model_serving/_index.md>). For a list of regions supported for Model Serving, see [Region availability](<../15_Machine_learning/model_serving_limits.md#region-availability>).

Models in `system.ai` are available to all account users by default. A metastore admin can manage access to the `system.ai` schema and its models without an account admin. See [Foundation model Unity Catalog permissions](<model_uc_permissions.md>).

![Locate and serve a foundation model in Unity Catalog.](<../_media/serve_pretrained_model_e7761f_fbf60b.png>)
