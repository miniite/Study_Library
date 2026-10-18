---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/04_Coming_from_TorchDistributor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - Coming from TorchDistributor

[← Migrate from `serverless_gpu`](<03_Migrate_from_serverless_gpu.md>) · [Full example →](<05_Full_example.md>) · section 4/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you run distributed training using [TorchDistributor](<../spark_pytorch_distributor.md>) on Spark clusters and your workload fits on a single node, the `@distributed` API is the recommended replacement on AI Runtime. Your DDP, FSDP, or DeepSpeed model code doesn't change.

| Feature | `@distributed` API | TorchDistributor |
| --- | --- | --- |
| Infrastructure | Fully serverless, no cluster management | Requires a Spark cluster with GPU workers |
| Setup | Single decorator, minimal configuration | Requires Spark cluster and TorchDistributor setup |
| Framework support | PyTorch DDP, FSDP, DeepSpeed | Primarily PyTorch DDP |
| Data loading | Inside the decorator, uses Unity Catalog volumes (`UCVolumeDataset` for streaming file data) | Via Spark or filesystem |

To migrate a single-node workload:

- Replace the `TorchDistributor(...).run(train_fn, ...)` call with the `@distributed` decorator on `train_fn`, then launch with `train_fn.distributed(...)`.
- Remove the Spark cluster and GPU worker configuration. Connect your notebook to an 8xH100 accelerator instead. `@distributed` uses all eight GPUs by default.
- Move data loading inside the decorated function. See [Data loading](#data-loading).
- Keep your existing DDP, FSDP, or DeepSpeed model code. The decorator supports all three.

`@distributed` runs on a single node (see [Limitations](#limitations)), so it does not replace every TorchDistributor workload. Keep workloads that depend on Spark integration on TorchDistributor. To run distributed training from your local machine or across multiple nodes, use the AI Runtime CLI instead, which is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Use the Databricks CLI with AI Runtime](<../cli.md>).
