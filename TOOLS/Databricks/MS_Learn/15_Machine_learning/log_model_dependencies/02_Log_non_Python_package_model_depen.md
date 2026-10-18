---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/log_model_dependencies/02_Log_non_Python_package_model_depen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log model dependencies - Log non-Python package model dependencies

[← Log Python package model dependencies](<01_Log_Python_package_model_dependenc.md>) · [Deploy models with dependencies →](<03_Deploy_models_with_dependencies.md>) · section 2/3 of [Log model dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to log a model and its dependencies alongside the model artifact to ensure they are available and reproducible in your production environment; for example when deploying a model from the MLflow Tracking Server or Model Registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies](https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow does not automatically pick up non-Python dependencies, such as Java packages, R packages, and native packages (such as Linux packages). For these packages, you need to log additional data.

- Dependency list: Databricks recommends logging an artifact with the model specifying these non-Python dependencies. This could be a simple `.txt` or `.json` file. [mlflow.pyfunc.log\_model](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model) allows you to specify this additional artifact using the `artifacts` argument.
- Custom packages: Just as for custom Python dependencies above, you need to ensure that the packages are available in your deployment environment. For packages in a central location such as Maven Central or your own repository, make sure that the location is available at scoring or serving time. For private packages not hosted elsewhere, you can log packages along with the model as artifacts.
