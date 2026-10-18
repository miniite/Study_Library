---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_3"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-3"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model Registry improvements with MLflow 3

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-3)

<!-- explainer:start -->
> **From Microsoft Learn** - This page describes the new MLflow 3 model registry, which displays model metrics and parameters for runs across experiments and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-3](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-3); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes improvements to the Model Registry in MLflow 3.

In MLflow 3, the Unity Catalog model registry has been enhanced to make it easier to find model parameters and performance data. When you register a `LoggedModel` to the Unity Catalog model registry, all of its metrics and parameters are available in the model registry UI and from the API. You can see model performance metrics across all MLflow experiments and workspaces on a single page. For more information about `LoggedModel`, see [Track and compare models using MLflow Logged Models](<logged_model/_index.md>).

![model version page in catalog explorer](<../_media/mlflow3_model_version_page_194c0c_a6eaff.png>)

From the **Traces** panel, you can see traces associated with the Model ID from development and evaluation (`mlflow.evaluate()` runs) alongside traces from online serving in endpoints. You can use the search box to filter traces, as well as click on a trace to see the full set of spans.

![Traces tab of model version page in Unity Catalog showing details of multiple traces.](<../_media/uc_model_version_traces_c98725_8ddb4b.png>)

## Additional resources

To learn more about other new features of MLflow 3, see the following articles:

- [Track and compare models using MLflow Logged Models](<logged_model/_index.md>).
- [MLflow 3 deployment jobs](<deployment_job/_index.md>).
