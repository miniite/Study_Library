---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ai_runtime"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Runtime

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/)

<!-- explainer:start -->
> **From Microsoft Learn** - AI Runtime is serverless GPU compute on Databricks for deep learning. Get started, explore features, browse examples, and learn more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Runtime is a serverless GPU compute offering at Databricks intended for [deep learning](https://www.databricks.com/blog/what-is-deep-learning) workloads. You can use AI Runtime to train and fine-tune custom models using your favorite frameworks and get state-of-the-art efficiency, performance, and quality.

## Get started

Run your first workload in minutes using our quickstart guides.

| Get started | Description |
| --- | --- |
| [🚀 Databricks CLI quickstart](<quickstart.md>) | Coming from a Slurm or Kubernetes cluster? Train on AI Runtime from your terminal in minutes. |
| [📓 Notebook quickstart](<quickstart_e8e0d4.md>) | Attach your notebook to a GPU in seconds and develop interactively. |
| [⚡ Ray](<ray/_index.md>) | Coming from a Ray cluster? Run Ray on AI Runtime with dashboard support. |
| [🧭 Overview](<overview.md>) | Learn the key things about AI Runtime in two minutes: available GPUs, how it works, and limitations. |

## Features

AI Runtime is a full-stack GPU platform, with many ways to connect to GPUs, built-in observability and debugging tools, and pre-built environments.

**Connect to Serverless GPUs**: Reach serverless GPUs from wherever you work.

| Feature | Description |
| --- | --- |
| [Notebooks](<connecting.md#gpu-compute>) | Attach a notebook to serverless GPU compute and develop interactively, with no cluster setup. |
| [IDE over SSH](<ssh_tunnel/_index.md>) | Connect from your IDE or terminal over an SSH tunnel to work on a GPU node directly. |
| [Databricks CLI](<cli.md>) | Submit and manage distributed GPU training jobs from your laptop using YAML job configs. |
| [AI agents](<cli.md#ai-agent>) | Use the `databricks-ai-runtime` agent skill to submit, monitor, and manage GPU training jobs from your AI agent. |
| [Ray](<ray/_index.md>) | Run Ray Core, Ray Data, Ray Train, and Ray Tune on serverless GPU compute. |

**Managing Dependencies**: Control the Python and system libraries your workload runs with.

| Feature | Description |
| --- | --- |
| [Pre-built environments](<environment/_index.md>) | Start from a minimal Standard environment or a Databricks AI environment pre-loaded with ML frameworks. |

**Loading data into GPUs**: Feed training data to your GPUs efficiently.

| Feature | Description |
| --- | --- |
| [Efficient data loaders](<dataloading.md>) | Stream data from Unity Catalog volumes with fault-tolerant loaders built for high GPU utilization. |

**Debugging and Observability**: Track experiments, inspect output, and diagnose failures.

| Feature | Description |
| --- | --- |
| [MLflow for deep learning](<tracking_observability/_index.md>) | Track experiments, metrics, and runs with MLflow. |
| [Logs viewer](<tracking_observability/_index.md>) | View training output and monitor GPU resource usage while your code runs. |
| [Debugging with agents](<../11_Genie/genie_code_d60cf5.md>) | Use Genie Code to generate training code, resolve environment issues, and debug GPU failures. |

**Scheduling and real-time serving**: Move from interactive development to scheduled jobs and endpoints.

| Feature | Description |
| --- | --- |
| [Schedule GPU workloads](<productionizing_training_workloads/_index.md>) | Deploy training code with Declarative Automation Bundles, schedule runs, and build multi-task GPU and CPU workflows. |
| [Serve your models](<model_serving/_index.md>) | Deploy your trained models behind a scalable endpoint with Model Serving. |

## Examples

Explore end-to-end notebook and Databricks CLI examples for AI Runtime.

| Example | Description |
| --- | --- |
| [Classic machine learning](<gpu_classic_ml.md>) | GPU-accelerated XGBoost, zero-shot tabular prediction, and time series forecasting. |
| [Recommendation systems](<gpu_recommendation.md>) | Train deep-learning recommender models, such as two-tower architectures. |
| [Computer vision](<gpu_computer_vision.md>) | Object detection and image classification workloads on GPUs. |
| [Post-training OSS models (LLMs)](<gpu_llms.md>) | Fine-tune and post-train open-source LLMs with LoRA, full fine-tuning, and libraries like TRL, Unsloth, and Axolotl. |
| [Batch inference](<gpu_batch_inference.md>) | Run large-scale batch inference with Ray Data and vLLM across multiple GPUs. |
| [Multi-GPU distributed training](<gpu_distributed_training.md>) | Scale training across multiple GPUs and nodes with DDP, FSDP, and DeepSpeed. |

## Guides

Task-focused guides for migrating workloads to AI Runtime and getting the most out of your GPUs.

| Guide | Description |
| --- | --- |
| [Migrate from Slurm](<migrate_from_slurm.md>) | Map your Slurm batch scripts, distributed launchers, and shared storage onto the Databricks CLI. |
| [Migrate classic GPU workloads](<guides.md>) | Move an existing deep learning workload from a classic Databricks cluster to AI Runtime. |
| [Performance and resiliency](<performance_and_resiliency/_index.md>) | Improve training throughput and make long-running jobs more resilient to failures. |

## Additional resources

Find helpful content: the latest product updates and how AI Runtime works under the hood.

| Resource | Description |
| --- | --- |
| [Product updates](https://www.databricks.com/blog/introducing-ai-runtime-scalable-serverless-nvidia-gpus-databricks-training-and-finetuning) | See the latest AI Runtime product updates and announcements. |
| [How AI Runtime works under the hood](https://www.databricks.com/blog/how-we-keep-gpus-reliable-across-databricks-ai) | Read how Databricks keeps GPUs reliable across AI Runtime. |
