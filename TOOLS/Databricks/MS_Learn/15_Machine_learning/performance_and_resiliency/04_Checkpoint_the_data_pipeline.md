---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/performance_and_resiliency/04_Checkpoint_the_data_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve training performance and resiliency on AI Runtime - Checkpoint the data pipeline

[← Recover automatically from the most recent valid checkpoint](<03_Recover_automatically_from_the_mos.md>) · [overview ↑](<_index.md>) · section 4/4 of [Improve training performance and resiliency on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Code patterns for fast, fault-tolerant training on AI Runtime: overlapped data loading, distributed checkpointing, recovery, and pipeline resumption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A model checkpoint captures model and optimizer state, but not the position of your data pipeline within the dataset. Suppose you restore the model at step 1,900 but the dataloader restarts from the beginning of the dataset. The resumed run re-trains on examples already seen this epoch and skips examples near the interruption point, silently biasing the data distribution with no error.

To resume on the correct data, track your position in the dataset as part of your own training state and restore it on resume. There are four points to consider:

### Track a sample or shard offset

Record how far into the epoch you have progressed by using a global sample index, batch count, or list of consumed shard IDs in the checkpoint state dict, and skip ahead to that position when you resume. This keeps the data position under your explicit control rather than relying on a dataloader to serialize its internal state.

```python
# Include the data position in the checkpoint state dict:
state_dict = {
    "model": model_sd,
    "optim": optim_sd,
    "step": step,
    "epoch": epoch,
    "samples_seen": samples_seen,  # your own counter, advanced each batch
}
```

For a map-style dataset with a deterministic sampler, skip the batches already consumed in this epoch when resuming. Because the sampler order is deterministic for a given `(seed, epoch)` (see [Make the pipeline deterministic](#make-the-pipeline-deterministic)), fast-forwarding reproduces the exact position:

```python
resume_batch = state["samples_seen"] // batch_size

for epoch in range(start_epoch, num_epochs):
    sampler.set_epoch(epoch)
    for batch_idx, batch in enumerate(loader):
        # On the resumed epoch only, skip batches already processed.
        if epoch == start_epoch and batch_idx < resume_batch:
            continue
        train_step(batch)
        samples_seen += batch_size
```

For a sharded, streaming dataset, track the set of completed shards instead and hand the resumed run only the shards that remain. This avoids replaying an entire epoch's worth of batches just to reach the interruption point:

```python
# Filter the shard list down to work not yet done, then build the loader from it.
remaining = [s for s in all_shards if s not in state["completed_shards"]]
dataset = ShardDataset(remaining)
```

### Checkpoint a custom dataset's internal state

If you write your own dataset, give it methods to serialize and restore its own position, and fold that state into the checkpoint. This keeps the resume logic next to the iteration logic and the dataset knows exactly what it needs to fast-forward (current shard, offset within it, shuffle buffer contents, and so on) rather than the training loop reconstructing it from an external counter.

```python
from torch.utils.data import IterableDataset

class ResumableShardDataset(IterableDataset):
    """A streaming dataset that can checkpoint and restore its own position."""

    def __init__(self, shards):
        self._shards = shards
        self._shard_idx = 0      # position advanced during __iter__
        self._offset = 0

    def state_dict(self):
        return {"shard_idx": self._shard_idx, "offset": self._offset}

    def load_state_dict(self, state):
        self._shard_idx = state["shard_idx"]
        self._offset = state["offset"]

    def __iter__(self):
        for i in range(self._shard_idx, len(self._shards)):
            self._shard_idx = i
            for j, example in enumerate(self._read_shard(self._shards[i])):
                if j < self._offset:
                    continue  # skip examples already consumed from this shard
                self._offset = j + 1
                yield example
            self._offset = 0
```

```python
# Save and restore the dataset position with the rest of the checkpoint state.
state_dict["dataset"] = dataset.state_dict()
# On resume:
dataset.load_state_dict(state["dataset"])
```

### Restart from an epoch boundary

If skip-ahead is impractical, checkpoint only at epoch boundaries and resume at the start of the next epoch. The run then sees every example exactly once per epoch across the interruption, at the cost of losing up to one epoch of progress per failure. This is simplest when epochs are short relative to the failure rate.

### Make the pipeline deterministic

Either strategy only resumes on the correct data if the pipeline is reproducible from saved state. Shuffling and augmentation draw from RNGs, so seed them and carry their state in the checkpoint. Otherwise the shuffle and augmentation order after restart does not match the order before the interruption, and a skip-ahead offset points at the wrong samples.

To resume midway through a pipeline rather than only at an epoch boundary, the RNGs driving shuffling and augmentation must themselves be checkpointable. Seeding alone reproduces the sequence from the start, but not the point you were interrupted at. Use RNG objects whose internal state you can serialize, and checkpoint that state so each RNG continues from exactly where it left off. Relying on a global RNG that is only re-seeded at epoch start replays the same draws from the beginning of the epoch, which no longer matches a mid-epoch skip-ahead offset.

Seed all sources of randomness:

```python
import random
import numpy as np
import torch

def seed_everything(seed: int):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
```

Save and restore RNG state alongside the model so augmentation and shuffle sequences continue seamlessly:

```python
# Save
state_dict["rng"] = {
    "python": random.getstate(),
    "numpy": np.random.get_state(),
    "torch": torch.get_rng_state(),
    "cuda": torch.cuda.get_rng_state_all(),
}

# Load
rng = state["rng"]
random.setstate(rng["python"])
np.random.set_state(rng["numpy"])
torch.set_rng_state(rng["torch"])
torch.cuda.set_rng_state_all(rng["cuda"])
```

If you use a `DistributedSampler` instead of a stateful dataloader, call `sampler.set_epoch(epoch)` at the start of each epoch. Because the shuffle is a deterministic function of `(seed, epoch)`, restoring the epoch counter reproduces the exact permutation:

```python
for epoch in range(start_epoch, num_epochs):
    sampler.set_epoch(epoch)  # deterministic reshuffle per epoch
    for batch in loader:
        ...
```

Note

For data pipeline correctness you need the data order and augmentation stream to be reproducible, which the seeding and RNG checkpointing above provide. You generally do not need bitwise-identical forward passes; `torch.use_deterministic_algorithms(True)` forces deterministic kernels but can reduce throughput and does not cover every operation.

## Related pages

- [Load data on AI Runtime](<../dataloading.md>): loading tabular and unstructured data through Unity Catalog.
- [Experiment tracking and observability](<../tracking_observability/_index.md>): MLflow experiment tracking, viewing logs, and GPU resource monitoring.
- [Distributed training in notebooks](<../distributed_training/_index.md>): the `@distributed` decorator and multi-GPU training.
