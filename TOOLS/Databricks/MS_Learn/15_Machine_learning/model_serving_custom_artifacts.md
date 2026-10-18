---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_custom_artifacts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-custom-artifacts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package custom artifacts for Model Serving

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-custom-artifacts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to make your model's file and artifact dependencies available for model serving on a Model Serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-custom-artifacts](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-custom-artifacts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to ensure your model's file and artifact dependencies are available on your [Deploy models using Model Serving](<model_serving/_index.md>) endpoint.

## Requirements

MLflow 1.29 and above

## Package artifacts with models

When your model requires files or artifacts during inference, you can package them into the model artifact when you log the model.

If you are working with Azure Databricks notebooks, a common practice is to have these files reside in [Unity Catalog volumes](<../06_Data_guides/files_9adc0c/_index.md>). Models are also sometimes configured to download artifacts from the internet (such as HuggingFace Tokenizers). Real-time workloads at scale perform best when all required dependencies are statically captured at deployment time. For this reason, Model Serving requires that Unity Catalog volumes artifacts are packaged into the model artifact itself using MLflow interfaces. Network artifacts loaded with the model should be packaged with the model whenever possible.

With the MLflow command [log\_model()](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model) you can log a model and its dependent artifacts with the `artifacts` parameter.

```python
mlflow.pyfunc.log_model(
    ...
    artifacts={'model-weights': "/Volumes/catalog/schema/volume/path/to/file", "tokenizer_cache": "./tokenizer_cache"},
    ...
)
```

In PyFunc models, these artifacts' paths are accessible from the `context` object under `context.artifacts`, and they can be loaded in the standard way for that file type.

For example, in a custom MLflow model:

```python
class ModelPyfunc(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        self.model = torch.load(context.artifacts["model-weights"])
        self.tokenizer = transformers.BertweetTokenizer.from_pretrained("model-base", local_files_only=True, cache_dir=context.artifacts["tokenizer_cache"])
    ...
```

After your files and artifacts are packaged within your model artifact, you can serve your model to a [Model Serving endpoint](<create_manage_serving_endpoints/_index.md>).
