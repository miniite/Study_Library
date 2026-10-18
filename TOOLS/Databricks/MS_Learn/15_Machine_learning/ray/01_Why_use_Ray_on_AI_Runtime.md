---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray/01_Why_use_Ray_on_AI_Runtime"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ray on AI Runtime - Why use Ray on AI Runtime

[← overview](<_index.md>) · [Use Ray in notebooks →](<02_Use_Ray_in_notebooks.md>) · section 1/5 of [Ray on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Run Ray workloads on AI Runtime from notebooks or the CLI, with examples for training, batch inference, data processing, and tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ray is commonly used to distribute Python workloads such as model training, batch inference, data processing, and hyperparameter tuning. On AI Runtime, Ray can access data in Unity Catalog volumes, track experiments with MLflow, and run as part of production workflows.

You can use common Ray libraries such as [Ray Core](https://docs.ray.io/en/latest/ray-core/walkthrough.html), [Ray Data](https://docs.ray.io/en/latest/data/data.html), [Ray Train](https://docs.ray.io/en/latest/train/train.html), and [Ray Tune](https://docs.ray.io/en/latest/tune/index.html) on AI Runtime. Existing Ray workloads can continue to use the libraries' standard APIs.

## How Ray works with AI Runtime

Every Ray application runs on a Ray cluster, which can contain one or more nodes. AI Runtime provisions the nodes, and Ray schedules tasks and actors across their available CPU and GPU resources. How you start Ray depends on the execution interface:

| Interface | Nodes | Start Ray |
| --- | --- | --- |
| Notebook | The single node attached to the notebook | Call `ray_init()` from the AI Runtime SDK (`databricks.air`) |
| Databricks CLI | A fixed set of one or more nodes | Start the head on node 0 and join the remaining nodes as workers using a reusable bootstrap script |
