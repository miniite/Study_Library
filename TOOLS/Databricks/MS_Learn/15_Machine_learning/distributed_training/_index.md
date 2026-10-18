---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks

**Learn page, split into 7 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training)

<!-- explainer:start -->
> **From Microsoft Learn** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The `@distributed` decorator from the [Databricks AI Runtime SDK](https://api-docs.databricks.com/python/databricks-sdk-air/index.html) (`databricks-sdk-air`) is the most convenient way to run distributed training from a Databricks notebook. Decorate your training function, call it, and AI Runtime runs it across all GPUs on the node your notebook is connected to. The same code scales from single-GPU to multi-GPU with no cluster to provision and no distributed launcher to configure.

Key points on this page:

- The `@distributed` decorator runs a training function across every GPU on your node from inside a notebook.
- It supports PyTorch DDP, FSDP, and DeepSpeed, and moves single-GPU code to multi-GPU with minimal changes.
- Connect your notebook to an **8xH100** accelerator for full multi-GPU training. By default, `@distributed` uses every GPU on the node.

Note

This page covers distributed training from Databricks notebooks with the Databricks AI Runtime SDK. To submit distributed training workloads from your local machine, use the Databricks CLI commands for AI Runtime, which are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Use the Databricks CLI with AI Runtime](<../cli.md>).

## Sections (read in order)

1. [Quickstart](<01_Quickstart.md>)
2. [How the `@distributed` decorator works](<02_How_the_distributed_decorator_work.md>)
3. [Migrate from `serverless_gpu`](<03_Migrate_from_serverless_gpu.md>)
4. [Coming from TorchDistributor](<04_Coming_from_TorchDistributor.md>)
5. [Full example](<05_Full_example.md>)
6. [Data loading](<06_Data_loading.md>)
7. [Limitations](<07_Limitations.md>)
