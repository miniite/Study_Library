---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/02_How_the_distributed_decorator_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - How the `@distributed` decorator works

[← Quickstart](<01_Quickstart.md>) · [Migrate from `serverless_gpu` →](<03_Migrate_from_serverless_gpu.md>) · section 2/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you call a decorated function with `.distributed()`, AI Runtime handles the mechanics that you would otherwise configure by hand with a distributed launcher:

- **Serialization and fan-out**: The function is serialized and launched on each selected GPU. Every GPU runs a copy of the function with the same arguments.
- **Environment synchronization**: The Python environment and dependencies are replicated across all ranks, so every process runs the same code.
- **Rank environment variables**: Standard variables such as `LOCAL_RANK` are populated for each process. Read them in your function to place the model and data on the correct device.
- **Result collection**: Return values are collected from all ranks and returned to the caller.
- **MLflow tracking**: Each `.distributed()` call creates an MLflow run, or a nested child run if one is already active, so metrics logged from your function land on the same run.
- **Lifecycle and timeout**: Distributed execution runs within the lifecycle of the notebook. Terminating the notebook terminates the run. The decorator has a default timeout of 3 hours. Pass `timeout` in seconds to change it, or `timeout=None` to disable it. Custom timeouts require GPU environment v5 and above.

The API builds on the standard PyTorch libraries: [Distributed Data Parallel](https://docs.pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html#torch.nn.parallel.DistributedDataParallel) (DDP), [Fully Sharded Data Parallel](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html) (FSDP), and [DeepSpeed](https://github.com/deepspeedai/DeepSpeed).
