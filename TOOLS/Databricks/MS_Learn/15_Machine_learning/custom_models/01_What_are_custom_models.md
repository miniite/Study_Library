---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_models/01_What_are_custom_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom models overview - What are custom models?

[← overview](<_index.md>) · [Log ML models →](<02_Log_ML_models.md>) · section 1/7 of [Custom models overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about logging custom models, compute types, dependencies, and expectations for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Serving can deploy any Python model or [custom code](<../deploy_custom_python_code.md>) as a production-grade API using CPU or GPU compute resources. Databricks refers to such models as **custom models**. These ML models can be trained using standard ML libraries like scikit-learn, XGBoost, PyTorch, and HuggingFace transformers and can include any Python code.

To deploy a **custom model**,

1. Log the model or code in the MLflow format, using either native [MLflow built-in flavors](https://mlflow.org/docs/latest/models.html#built-in-model-flavors) or [pyfunc](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#module-mlflow.pyfunc).
2. After the model is logged, register it in the Unity Catalog (recommended) or the workspace registry.
3. From here, you can create a model serving endpoint to deploy and query your model.
   1. See [Create custom model serving endpoints](<../create_manage_serving_endpoints/_index.md>)
   2. See [Query serving endpoints for custom models](<../score_custom_model_endpoints/_index.md>).

For a complete tutorial on how to serve custom models on Databricks, see [Model serving tutorial](<../model_serving_intro.md>).

Databricks also supports serving foundation models for AI applications, see [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) and [External models](<../../12_Unity_Gateway/external_models/_index.md>) for supported models and compute offerings.
