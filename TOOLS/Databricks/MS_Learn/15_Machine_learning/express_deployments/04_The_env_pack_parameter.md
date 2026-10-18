---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/express_deployments/04_The_env_pack_parameter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Express deployments for model serving endpoints - The `env_pack` parameter

[← Deploy a reranker on GPU](<03_Deploy_a_reranker_on_GPU.md>) · [overview ↑](<_index.md>) · section 4/4 of [Express deployments for model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use express deployments to speed up the model serving deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The quickstart above shows an express deployment for a GPU model. Express deployments also work for CPU models. In every case, you enable express deployment by passing `env_pack` to `register_model`:

```python
import mlflow
from mlflow.utils.env_pack import EnvPackConfig

mlflow.register_model(
    model_info.model_uri,
    model_name,
    env_pack=EnvPackConfig(name="databricks_model_serving"),
)
```

`env_pack` packs and stages the model artifacts and the dependencies you added to the notebook session at registration time, which is why registration takes longer than a call without `env_pack`.

`EnvPackConfig` accepts an `install_dependencies` parameter (`True` by default). When `True`, the model's dependencies are installed in the current environment to confirm the environment is valid.

Note

Registration can fail in workspaces without internet access, or when the model depends on custom libraries, if `install_dependencies` is `True`. In these cases, set `install_dependencies` to `False`.

You can substitute the string `"databricks_model_serving"` for `EnvPackConfig(...)` as a shorthand. It is equivalent to `EnvPackConfig(name="databricks_model_serving", install_dependencies=True)`.
