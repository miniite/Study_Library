---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_models/04_Deployment_container_and_dependenc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom models overview - Deployment container and dependencies

[← Compute type](<03_Compute_type.md>) · [Expectations and limitations →](<05_Expectations_and_limitations.md>) · section 4/7 of [Custom models overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about logging custom models, compute types, dependencies, and expectations for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During deployment, a production-grade container is built and deployed as the endpoint. This container includes libraries automatically captured or specified in the MLflow model. The base image may include some system-level dependencies, but application-level dependencies must be explicitly specified in your MLflow model.

If not all required dependencies are included in the model, you might encounter dependency errors during deployment. When running into model deployment issues, Databricks recommends you test the model locally.

### Package and code dependencies

Custom or private libraries can be added to your deployment. See [Use custom Python libraries with Model Serving](<../private_libraries_model_serving.md>).

For MLflow native flavor models, the necessary package dependencies are automatically captured.

For custom `pyfunc` models, dependencies can be explicitly added. For detailed information about logging requirements and best practices, see the [MLflow Models documentation](https://mlflow.org/docs/latest/models.html) and [MLflow Python API reference](https://mlflow.org/docs/latest/python_api/index.html).

You can add package dependencies using:

- The `pip_requirements` parameter:

  ```python
  mlflow.sklearn.log_model(model, "sklearn-model", pip_requirements = ["scikit-learn", "numpy"])
  ```
- The `conda_env` parameter:

  ```python
  conda_env = {
      'channels': ['defaults'],
      'dependencies': [
          'python=3.7.0',
          'scikit-learn=0.21.3'
      ],
      'name': 'mlflow-env'
  }

  mlflow.sklearn.log_model(model, "sklearn-model", conda_env = conda_env)
  ```
- To include additional requirements beyond what is automatically captured, use `extra_pip_requirements`.

  ```python
  mlflow.sklearn.log_model(model, "sklearn-model", extra_pip_requirements = ["sklearn_req"])
  ```

If you have code dependencies, these can be specified using `code_path`.

```python
  mlflow.sklearn.log_model(model, "sklearn-model", code_path=["path/to/helper_functions.py"],)
```

For information about validating and updating dependencies before deployment, see [Pre-deployment validation for Model Serving](<../model_serving_pre_deployment_validation.md>).
