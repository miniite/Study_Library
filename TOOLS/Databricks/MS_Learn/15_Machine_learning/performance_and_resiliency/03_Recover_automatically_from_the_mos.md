---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/performance_and_resiliency/03_Recover_automatically_from_the_mos"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve training performance and resiliency on AI Runtime - Recover automatically from the most recent valid checkpoint

[← Checkpoint with Distributed Checkpoint (DCP)](<02_Checkpoint_with_Distributed_Checkp.md>) · [Checkpoint the data pipeline →](<04_Checkpoint_the_data_pipeline.md>) · section 3/4 of [Improve training performance and resiliency on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Code patterns for fast, fault-tolerant training on AI Runtime: overlapped data loading, distributed checkpointing, recovery, and pipeline resumption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A run can be interrupted mid-save, leaving a partial checkpoint directory. `databricks.air.data.UCVolumeWriter` publishes the `.metadata` file to the volume only after the shard data files finish uploading, so the presence of `.metadata` is a reliable signal that a save completed. Use it to select the most recent valid checkpoint on restart.

```python
import os

def find_latest_valid(checkpoint_root):
    """Return the newest checkpoint directory that finished writing, or None."""
    candidates = sorted(
        (d for d in os.listdir(checkpoint_root) if d.startswith("step_")),
        key=lambda d: int(d.split("_")[1]),
        reverse=True,
    )
    for name in candidates:
        path = os.path.join(checkpoint_root, name)
        if os.path.exists(os.path.join(path, ".metadata")):  # save completed
            return path
    return None  # nothing valid; start fresh
```

A resilient training loop selects the latest valid checkpoint, restores from it, and checkpoints frequently. The checkpoint interval bounds lost work after an interruption, so frequent, cheap async saves keep recomputation small:

```python
CHECKPOINT_EVERY = 100

latest = find_latest_valid("/Volumes/my-catalog/my-schema/my-volume/checkpoints")
start_step = 0
if latest is not None:
    model_sd, optim_sd = get_state_dict(model, optimizer)
    state = {"model": model_sd, "optim": optim_sd, "step": 0}
    dcp.load(state, storage_reader=databricks.air.data.UCVolumeReader(latest))
    set_state_dict(
        model,
        optimizer,
        model_state_dict=state["model"],
        optim_state_dict=state["optim"],
    )
    start_step = state["step"]

for step in range(start_step, total_steps):
    train_step(...)
    if step % CHECKPOINT_EVERY == 0:
        save_async(step, model, optimizer)  # inexpensive, so run it often
```

This loop checkpoints model and optimizer state. It does not yet restore the data pipeline position, which is covered in the next section.
