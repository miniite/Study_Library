---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray/03_Use_Ray_with_the_Databricks_CLI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ray on AI Runtime - Use Ray with the Databricks CLI

[← Use Ray in notebooks](<02_Use_Ray_in_notebooks.md>) · [Work with data and Databricks features →](<04_Work_with_data_and_Databricks_feat.md>) · section 3/5 of [Ray on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Run Ray workloads on AI Runtime from notebooks or the CLI, with examples for training, batch inference, data processing, and tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Databricks CLI commands for AI Runtime](<../cli.md>) support single-node and multi-node Ray workloads. In the workload configuration, specify a fixed `accelerator_type` and the total `num_accelerators`. The [Ray Core getting started recipe](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/getting-started/core) includes a reusable bootstrap script. In the workload's `command`, set `RAY_ENTRYPOINT` to the path of your Python file and run the bootstrap script. The bootstrap script does the following:

- On node 0, it starts the Ray head and runs the configured entry point.
- On every other node, it starts a Ray worker and keeps it connected while the entry point runs.
- After the entry point finishes, it stops the Ray processes.

In the application, connect to the cluster with `ray.init(address="auto")`.

With the Standard environment, add `ray` or the required extra, such as `ray[data]`, `ray[train]`, or `ray[tune]`, to the workload dependencies. Databricks AI v6 includes Ray.

### Get started with Ray

The following minimal examples introduce the main Ray libraries and share the same cluster bootstrap pattern.

| Example | Description |
| --- | --- |
| [Ray Core](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/getting-started/core) | Start a Ray cluster on two A10 GPUs and schedule one Ray Core task per GPU. |
| [Ray Train](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/getting-started/train) | Train a small multilayer perceptron on synthetic data with one Ray Train worker per GPU. |
| [Ray Data](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/getting-started/data) | Run a synthetic data processing pipeline across a Ray cluster. |
| [Ray Tune](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/getting-started/tune) | Tune a small multilayer perceptron on synthetic data with one trial per GPU. |

### Additional CLI examples

| Example | Description |
| --- | --- |
| [ResNet-50 fine-tuning with Ray Train](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/train/resnet50-imagenette) | Fine-tune ResNet-50 with one distributed data parallel worker per A10 GPU across two nodes. |
| [Qwen2.5-3B fine-tuning with Ray Train](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/train/sft-qwen2.5-3b-torchtrainer) | Fine-tune Qwen2.5-3B with one distributed data parallel worker per GPU on an 8x H100 node. |
| [Batch inference with Ray Data and vLLM](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/data/batch-inference-qwen2.5-7b-instruct-vllm) | Generate responses with Qwen2.5-7B-Instruct and write the results to a Unity Catalog volume as Parquet. |
| [LoRA hyperparameter search with Ray Tune](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/tune/hyperparameter-search-qwen2.5-0.5b-lora-asha) | Search LoRA configurations for Qwen2.5-0.5B across four A10 GPUs and stop underperforming trials with the ASHA scheduler. |
| [XGBoost hyperparameter search with Ray Tune](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/tune/hyperparameter-search-xgboost-asha) | Search XGBoost hyperparameters across four A10 GPUs, log the best configuration to MLflow, and register the model in Unity Catalog. |
