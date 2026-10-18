---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_models/03_Compute_type"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom models overview - Compute type

[← Log ML models](<02_Log_ML_models.md>) · [Deployment container and dependencies →](<04_Deployment_container_and_dependenc.md>) · section 3/7 of [Custom models overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about logging custom models, compute types, dependencies, and expectations for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Serving provides a variety of CPU and GPU options for deploying your model. When deploying with a GPU, you must make sure that your code is set up so that predictions are run on the GPU, using the methods provided by your framework. MLflow does this automatically for models logged with the PyTorch or Transformers flavors.

The `CPU_MEDIUM` and `CPU_LARGE` workload types let you trade concurrency for more memory per worker on the same CPU hardware. Use them when your model needs more memory than standard `CPU` provides.

| Workload type | GPU instance | Memory |
| --- | --- | --- |
| `CPU` |  | 4GB per concurrency |
| `CPU_MEDIUM` |  | 8GB per concurrency |
| `CPU_LARGE` |  | 16GB per concurrency |
| `GPU_SMALL` | 1xT4 | 16GB per concurrency |
| `GPU_LARGE` | 1xA100 | 80GB per concurrency |
| `GPU_LARGE_2` | 2xA100 | 160GB per concurrency |
| `GPU_LARGE_4` | 4xA100 | 320GB per concurrency |
