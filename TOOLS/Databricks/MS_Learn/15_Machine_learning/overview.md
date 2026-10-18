---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/overview)

<!-- explainer:start -->
> **From Microsoft Learn** - AI Runtime is serverless GPU compute on Databricks for training and fine-tuning custom AI and deep learning models on A10 and H100 GPUs, with no cluster setup.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/overview](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Runtime is a compute offering at Databricks intended for [deep learning](https://www.databricks.com/blog/what-is-deep-learning) workloads, and brings GPU support for Databricks Serverless. You can use AI Runtime to train and fine-tune custom models using your favorite frameworks and get state-of-the-art efficiency, performance, and quality. For an overview of how [serverless compute](<../17_Architecture/high_level_architecture.md#serverless-compute-plane>) fits into the Databricks architecture, see [Serverless workspace architecture](<../17_Architecture/high_level_architecture.md#serverless-workspace-architecture>).

## Key features

AI Runtime combines managed GPU infrastructure with a runtime built for deep learning:

- **Fully managed GPU infrastructure**: Serverless, flexible access to GPUs and no cluster configuration, driver selection, or autoscaling policies to manage.
- **A runtime dedicated for deep learning**: Choose either a minimal Standard environment for maximum flexibility over dependencies or a full-featured AI environment pre-loaded with popular ML frameworks.
- **Natively integrated** across notebooks, jobs, Unity Catalog, and MLflow for seamless development, data access, and experiment tracking.

## Hardware options

All AI Runtime accelerators provision a single node. The number of GPUs on that node depends on the accelerator type:

| Accelerator | GPUs per node | GPU memory | Best for | Distributed training |
| --- | --- | --- | --- | --- |
| 1xA10 | 1 | 24 GB | Small to medium ML and deep learning tasks such as classic ML models or fine-tuning smaller language models | Not supported (single GPU) |
| 1xH100 | 1 | 80 GB | Workloads that need more GPU memory than 1xA10 provides but do not require multi-GPU distributed training, such as fine-tuning medium-size language models | Not supported (single GPU) |
| 8xH100 | 8 | 80 GB per GPU | Large-scale AI workloads including training or fine-tuning massive models or running advanced deep learning tasks | Supported using the `@distributed` decorator, which uses all eight GPUs by default |

Tip

Only **8xH100** supports multi-GPU distributed training. For single-GPU workloads, choose **1xA10** or **1xH100** based on the GPU memory your model needs.

## Recommended use cases

Databricks recommends AI Runtime for any custom model training use cases that involve deep learning, large-scale classic workloads, or GPUs.

For example:

- LLM fine-tuning (LoRA, QLoRA, full fine-tuning)
- Computer vision (object detection, image classification)
- Deep-learning-based recommender systems
- Reinforcement learning
- Deep-learning-based time series forecasting

## Requirements

Before you start, confirm your workspace meets these requirements:

- Check [AI Runtime availability by Geo](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services#ds-availability) for supported Geos and cross-Geo processing requirements. GPU availability varies by workspace.
- A workspace admin must enable the AI Runtime preview in workspace settings. See [Manage Databricks previews](<../25_Administration/manage_previews.md>).

## Limitations

Keep the following limitations in mind when you plan an AI Runtime workload:

- AI Runtime only supports A10 and H100 accelerators.

- AI Runtime doesn't support the [compliance security profile](<../26_Security_compliance/security_profile.md>) for the FedRAMP High or DoD IL5 standards.
- Adding dependencies using the **Environments** panel is not supported for AI Runtime scheduled jobs. Install dependencies programmatically using `%pip install` in your notebook instead.
- For scheduled jobs on AI Runtime, auto recovery behavior for incompatible package versions that are associated with your notebook is not supported.
- AI Runtime connection attempts terminate after 15 minutes for interactive notebooks and after 24 hours for notebook jobs or CLI jobs. Connected notebook sessions and notebook jobs can run for up to two days, and CLI jobs can run for up to 14 days. For long-running model training jobs, implement checkpointing and restart the job when the maximum runtime is reached.
- AI Runtime provides on-demand access to GPU resources. While this leads to easy, flexible access to GPUs, there may be periods where capacity is constrained or unavailable in your region.
- AI Runtime leverages cross-region GPUs in certain cases during moments of high demand. There may be egress costs associated with such usage, and cross-region network connectivity might be limited at certain times.

## Connect to AI Runtime

You can connect to AI Runtime interactively from notebooks, an IDE terminal using an [SSH tunnel](<ssh_tunnel/_index.md>), scheduled jobs, the Jobs API, and Declarative Automation Bundles. For step-by-step instructions, see [Connect to AI Runtime from a notebook](<connecting.md>).

## Set up environment

AI Runtime offers two managed Python environments: a minimal Standard environment, and a full-featured Databricks AI environment that is pre-loaded with popular ML frameworks like PyTorch and Transformers. For details on choosing an environment, caching behavior, importing custom modules, and known limitations, see [Set up your environment](<environment/_index.md>).

Tip

Choose the **Standard** environment for full control over your dependency stack, or the **Databricks AI** environment to skip installing common frameworks like PyTorch and Transformers.

## Load data on AI Runtime

Understanding how data access works on AI Runtime is essential for a smooth experience. For details, see [Load data on AI Runtime](<dataloading.md>).

## Distributed training

AI Runtime supports distributed training across multiple GPUs on the single node your notebook is connected to. Using the `@distributed` decorator from the [Databricks AI Runtime SDK](https://api-docs.databricks.com/python/databricks-sdk-air/index.html) (`databricks.air`), you can launch multi-GPU workloads with PyTorch DDP, FSDP, or DeepSpeed with minimal configuration. For details, see [Distributed training in notebooks](<distributed_training/_index.md>).

Tip

Validate your workload on a single GPU before scaling to **8xH100** with the `@distributed` decorator.

## Ray on AI Runtime

AI Runtime supports Ray for distributed GPU workloads, including Ray Core, Ray Data, Ray Train, and Ray Tune. You can run single-node and multi-node Ray jobs on serverless GPU compute with no cluster setup. For details and examples, see [Ray on AI Runtime](<ray/_index.md>).

## Experiment tracking and observability

For MLflow integration, viewing logs, and GPU monitoring, see [Experiment tracking and observability](<tracking_observability/_index.md>). For model checkpointing, see [Improve training performance and resiliency on AI Runtime](<performance_and_resiliency/_index.md>).

## Productionize training workloads

Deploy an AI Runtime workload with Declarative Automation Bundles to run your own training code, build multi-task jobs that combine GPU and CPU tasks, schedule pipelines, and promote from development to production. See [Schedule GPU workloads and compose tasks](<productionizing_training_workloads/_index.md>).

## Genie Code for deep learning

Genie Code can help develop and troubleshoot deep learning workloads on AI Runtime. It can generate distributed training code, resolve environment and dependency issues, and investigate GPU and distributed workload failures. See [Use Genie Code with AI Runtime](<../11_Genie/genie_code_d60cf5.md>).

## Guides

For migration from classic workloads, examples, and troubleshooting, see [User guides for AI Runtime](<guides.md>). To move an existing Slurm training workload to AI Runtime, see [Migrate from Slurm](<migrate_from_slurm.md>).
