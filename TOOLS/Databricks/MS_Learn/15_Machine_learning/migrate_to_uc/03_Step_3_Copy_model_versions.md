---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/migrate_to_uc/03_Step_3_Copy_model_versions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workflows and models to Unity Catalog - Step 3. Copy model versions

[← Step 2. Assign Unity Catalog permissions to the model](<02_Step_2_Assign_Unity_Catalog_permis.md>) · [Step 4. Migrate model metadata →](<04_Step_4_Migrate_model_metadata.md>) · section 3/5 of [Migrate workflows and models to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Migrate models to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To copy model versions, use `copy_model_version()` with MLflow client >= `3.4.0`.

```python
import mlflow
from mlflow import MlflowClient

# Registry must be set to workspace registry
mlflow.set_registry_uri("databricks")
client = MlflowClient(registry_uri="databricks")

src_model_uri = f"models:/my_wmr_model/1"
uc_migrated_copy = client.copy_model_version(
   src_model_uri, "mycatalog.myschema.my_uc_model"
)
```

If the destination model does not exist in Unity Catalog, it is created by this API call.

Models in Unity Catalog require a signature. If the workspace model version doesn't have a signature, Databricks recommends that you create one by following the instructions in the [MLflow documentation](https://mlflow.org/docs/latest/ml/model/signatures/). Another alternative is to use the environment variable `MLFLOW_SKIP_SIGNATURE_CHECK_FOR_UC_REGISTRY_MIGRATION`. This environment variable is only available when you use `copy_model_version()` and requires MLflow version `3.4.0` or above. When this environment variable is set to `"true"`, a signature is not required.

For a script that you can use to migrate all of the model versions of a model in your workspace model registry to a destination Unity Catalog model, see [Migrate model versions from Workspace Model Registry to Unity Catalog](<../migrate_models.md>).
