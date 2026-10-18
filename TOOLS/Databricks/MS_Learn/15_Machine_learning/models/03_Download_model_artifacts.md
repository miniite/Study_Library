---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/models/03_Download_model_artifacts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log, load, and register MLflow models - Download model artifacts

[← Register models in the Model Registry](<02_Register_models_in_the_Model_Regis.md>) · [overview ↑](<_index.md>) · section 3/3 of [Log, load, and register MLflow models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to log, load and register MLflow models for model deployment. This article also includes guidance on how to log model dependencies so they are reproduced in your deployment environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/models](https://learn.microsoft.com/en-us/azure/databricks/mlflow/models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can download the logged model artifacts (such as model files, plots, and metrics) for a registered model with various APIs.

[Python API](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.artifacts.html#mlflow.artifacts.download_artifacts) example:

```python
mlflow.set_registry_uri("databricks-uc")
mlflow.artifacts.download_artifacts(f"models:/{model_name}/{model_version}")
```

[Java API](https://mlflow.org/docs/latest/java_api/org/mlflow/tracking/MlflowClient.html#downloadModelVersion-java.lang.String-java.lang.String-) example:

```java
MlflowClient mlflowClient = new MlflowClient();
// Get the model URI for a registered model version.
String modelURI = mlflowClient.getModelVersionDownloadUri(modelName, modelVersion);

// Or download the model artifacts directly.
File modelFile = mlflowClient.downloadModelVersion(modelName, modelVersion);
```

[CLI command](https://www.mlflow.org/docs/latest/cli.html#mlflow-artifacts-download) example:

```
mlflow artifacts download --artifact-uri models:/<name>/<version|stage>
```

## Deploy models for online serving

Note

Prior to deploying your model, it is beneficial to verify that the model is capable of being served. See the MLflow documentation for how you can use `mlflow.models.predict` to [validate models before deployment](https://www.mlflow.org/docs/latest/models.html#validate-models-before-deployment).

Use [Model Serving](<../model_serving/_index.md>) to host machine learning models registered in Unity Catalog model registry as REST endpoints. These endpoints are updated automatically based on the availability of model versions.
