---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/performance_and_resiliency/02_Checkpoint_with_Distributed_Checkp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve training performance and resiliency on AI Runtime - Checkpoint with Distributed Checkpoint (DCP)

[← Load data efficiently to minimize idle GPU time](<01_Load_data_efficiently_to_minimize.md>) · [Recover automatically from the most recent valid checkpoint →](<03_Recover_automatically_from_the_mos.md>) · section 2/4 of [Improve training performance and resiliency on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Code patterns for fast, fault-tolerant training on AI Runtime: overlapped data loading, distributed checkpointing, recovery, and pipeline resumption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use PyTorch [Distributed Checkpoint](https://docs.pytorch.org/docs/stable/distributed.checkpoint.html) (DCP) rather than `torch.save`. Every rank writes its own shard in parallel into a checkpoint directory, using the full aggregate I/O bandwidth and avoiding the memory spike of gathering all state to one rank. DCP also stores global tensor metadata, so a checkpoint saved on one number of GPUs can be resumed on a different number.

On AI Runtime, `databricks.air.data.UCVolumeWriter` and `databricks.air.data.UCVolumeReader` are the DCP storage backends. They stage all I/O through a fast local directory (`/tmp`, NVMe-backed on AIR GPU nodes) and upload to or download from a Unity Catalog volume, which is faster than writing shards directly to the FUSE mount.

```python
import torch.distributed.checkpoint as dcp
from torch.distributed.checkpoint.state_dict import get_state_dict, set_state_dict
import databricks.air.data

checkpoint_path = "/Volumes/my-catalog/my-schema/my-volume/checkpoints/step_1000"

# Save
model_sd, optim_sd = get_state_dict(model, optimizer)
state_dict = {"model": model_sd, "optim": optim_sd, "step": 1000}
dcp.save(state_dict, storage_writer=databricks.air.data.UCVolumeWriter(checkpoint_path))

# Load
model_sd, optim_sd = get_state_dict(model, optimizer)
state_dict = {"model": model_sd, "optim": optim_sd}
dcp.load(state_dict, storage_reader=databricks.air.data.UCVolumeReader(checkpoint_path))
set_state_dict(
    model,
    optimizer,
    model_state_dict=state_dict["model"],
    optim_state_dict=state_dict["optim"],
)
```

DCP is worth using even for pure data-parallel (DDP) training, where the weights are replicated across ranks. DCP writes a single deduplicated copy of the replicated weights while still capturing each rank's unique state (data position and RNG state, covered below), and it is the same API you need if you later move to FSDP or tensor parallelism.

### Save asynchronously

A synchronous save blocks training until the bytes are durable in the volume. For a large checkpoint, that is GPU idle time. `dcp.async_save` copies state to a staging buffer (fast) and then uploads in the background while training continues. Because each checkpoint costs almost no GPU time, you can afford to checkpoint far more often, which is what bounds lost work after an interruption.

Asynchronous saves require a CPU backend on the process group, so initialize it with both `gloo` and `nccl`:

```python
import torch.distributed as dist
import torch.distributed.checkpoint as dcp
from torch.distributed.checkpoint.state_dict import get_state_dict
import databricks.air.data

dist.init_process_group(backend="cpu:gloo,cuda:nccl")

checkpoint_future = None

def save_async(step, model, optimizer):
    global checkpoint_future
    # Ensure the previous async save finished before starting a new one.
    if checkpoint_future is not None:
        checkpoint_future.result()

    model_sd, optim_sd = get_state_dict(model, optimizer)
    state_dict = {"model": model_sd, "optim": optim_sd, "step": step}
    writer = databricks.air.data.UCVolumeWriter(f"/Volumes/my-catalog/my-schema/my-volume/checkpoints/step_{step}")
    checkpoint_future = dcp.async_save(state_dict, storage_writer=writer)
```
