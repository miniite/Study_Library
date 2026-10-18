---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray/02_Use_Ray_in_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ray on AI Runtime - Use Ray in notebooks

[← Why use Ray on AI Runtime](<01_Why_use_Ray_on_AI_Runtime.md>) · [Use Ray with the Databricks CLI →](<03_Use_Ray_with_the_Databricks_CLI.md>) · section 2/5 of [Ray on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Run Ray workloads on AI Runtime from notebooks or the CLI, with examples for training, batch inference, data processing, and tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When your notebook is connected to AI Runtime GPU compute, use [`ray_init()`](https://api-docs.databricks.com/python/databricks-sdk-air/api/reference.html#databricks.air.ray_init) from the Databricks AI Runtime SDK to start Ray on the attached node:

```python
from databricks.air import ray_init

ray_init()
```

`ray_init()` calls the standard `ray.init()` API, configures the Ray dashboard for access through the Databricks driver proxy, and prints the dashboard URL in the notebook output. Use the dashboard to inspect Ray jobs, tasks, actors, logs, and resource usage while your code runs.

Note

`ray_init()` requires environment version 5 and above. In version 5, import it from `serverless_gpu` instead of `databricks.air`. Databricks AI v6 includes Ray. If you use Standard v6, install Ray before calling `ray_init()`. See [Set up your environment](<../environment/_index.md>).

### Notebook examples

| Example | Description |
| --- | --- |
| [Ray Core hello world](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-core-hello-world) | Submit asynchronous GPU tasks on attached compute, inspect scheduling in the Ray dashboard, and retrieve the results. |
| [CIFAR-10 hyperparameter tuning with Ray Tune](<../sgc_ray_tune_cifar10/_index.md>) | Run concurrent fractional-GPU trials for a PyTorch image classifier and use the asynchronous successive halving algorithm (ASHA) to stop underperforming configurations early. |
| [Qwen2.5-32B batch inference with Ray Data and vLLM](<../sgc_raydata_vllm_batch_inference/_index.md>) | Run multilingual batch inference with eight persistent vLLM replicas on 8 H100 GPUs and save the results as Parquet in a Unity Catalog volume. |
