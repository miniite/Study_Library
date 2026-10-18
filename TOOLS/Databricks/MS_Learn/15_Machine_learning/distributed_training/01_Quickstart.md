---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/01_Quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - Quickstart

[← overview](<_index.md>) · [How the `@distributed` decorator works →](<02_How_the_distributed_decorator_work.md>) · section 1/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The examples on this page use the Databricks AI Runtime SDK, which is preinstalled in GPU environment version 6 and above. On version 5 and below, use the `serverless_gpu` package instead. See  [Migrate from `serverless_gpu`](#migrate-serverless-gpu). To connect a notebook to an accelerator, see  [Connect to a notebook](<../connecting.md#gpu-compute>).

Decorate your training function with `@distributed`, then call it with `.distributed()`:

```python
from databricks.air import distributed

# By default, @distributed uses every GPU on the node your notebook is connected
# to. To use fewer, pass num_accelerators (for example, num_accelerators=2).
@distributed()
def train():
    import os
    import torch
    import torch.distributed as dist

    # Bind this process to its own GPU before training.
    local_rank = int(os.environ["LOCAL_RANK"])
    torch.cuda.set_device(local_rank)
    device = torch.device(f"cuda:{local_rank}")
    dist.init_process_group("nccl")
    # ... build the model and data on `device`, then run your training loop ...
    dist.destroy_process_group()

train.distributed()
```

Distributed training requires an 8xH100 accelerator, which provisions a single node with 8 GPUs. By default, `@distributed` uses all eight GPUs. Set `num_accelerators` to use fewer. The `accelerator_type` parameter is also optional and automatically detected from the accelerator your notebook is connected to.

Each `.distributed()` call creates an MLflow run (or a nested child run if one is already active) and prints a run link in the cell output. For a complete, runnable walkthrough, see [Full example](#full-example).

## Supported frameworks

The `@distributed` API integrates with major distributed training libraries:

- **PyTorch Distributed Data Parallel (DDP)**: Standard multi-GPU data parallelism.
- **Fully Sharded Data Parallel (FSDP)**: Memory-efficient training for large models.
- **DeepSpeed**: Microsoft's optimization library for large model training.

For real training scenarios that use each library, see [distributed training examples](<../gpu_distributed_training.md>).
