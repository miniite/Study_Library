---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_manage_serving_endpoints/04_Notebook_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create custom model serving endpoints - Notebook examples

[← Modify a custom model endpoint](<03_Modify_a_custom_model_endpoint.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create custom model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create and configure model serving endpoints that serve custom models or custom code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following notebooks include different Databricks registered models that you can use to get up and running with model serving endpoints. For additional examples, see [Tutorial: Deploy and query a custom model](<../model_serving_intro.md>).

The model examples can be imported into the workspace by following the directions in [Import a notebook](<../../20_Notebooks/notebook_export_import.md#import-notebook>). After you choose and create a model from one of the examples, [register it in Unity Catalog](<../manage_model_lifecycle/_index.md>), and then follow the [UI workflow](#create) steps for model serving.

#### Train and register a scikit-learn model for model serving notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/train-register-scikit-model-serving.html)

#### Train and register a HuggingFace model for model serving notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/train-register-hugging-face-model-serving.html)
