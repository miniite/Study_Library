---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/performance_and_resiliency/01_Load_data_efficiently_to_minimize"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve training performance and resiliency on AI Runtime - Load data efficiently to minimize idle GPU time

[← overview](<_index.md>) · [Checkpoint with Distributed Checkpoint (DCP) →](<02_Checkpoint_with_Distributed_Checkp.md>) · section 1/4 of [Improve training performance and resiliency on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Code patterns for fast, fault-tolerant training on AI Runtime: overlapped data loading, distributed checkpointing, recovery, and pipeline resumption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A training step should overlap GPU compute with data preparation for the next step. On AI Runtime, all data access goes through Unity Catalog. For file-based datasets in Unity Catalog volumes, use `databricks.air.data.UCVolumeDataset`, which copies each file from the FUSE mount to a fast local cache on first access and yields the cached local path.

Pair it with `databricks.air.data.DataLoader`, a drop-in subclass of the PyTorch `DataLoader` tuned for serverless GPU I/O which fetches and caches files concurrently while the GPU computes.

```python
%pip install "databricks-sdk-air[data]"

import databricks.air.data

dataset = databricks.air.data.UCVolumeDataset("/Volumes/my-catalog/my-schema/my-volume/data")

loader = databricks.air.data.DataLoader(
    dataset,
    batch_size=64,
)

for batch in loader:
    local_paths = batch  # open these immediately; see the caching note below
    ...
```

Warning

The path yielded by `databricks.air.data.UCVolumeDataset` is **ephemeral**. The cache evicts least-recently-downloaded files once free disk drops below a threshold (default 10% of the cache filesystem, overridable with the `SGC_FSLAYER_MIN_FREE_DISK_BYTES` environment variable), so a path may be deleted as soon as you pull the next item. Open, decode, or copy it in the same loop iteration. Never store a returned path in a list or dict to reopen later.

Decode files by wrapping `databricks.air.data.UCVolumeDataset` in a second `IterableDataset` that consumes the path stream. The wrapper receives already-cached local paths, so parsing never touches the FUSE mount:

```python
from torch.utils.data import IterableDataset
from PIL import Image
import torchvision.transforms.functional as TF

class ImageDataset(IterableDataset):
    """Decodes each cached file path from UCVolumeDataset into a tensor."""

    def __init__(self, path_dataset: databricks.air.data.UCVolumeDataset):
        self._path_dataset = path_dataset

    def __iter__(self):
        for local_path in self._path_dataset:
            image = Image.open(local_path).convert("RGB")
            yield TF.to_tensor(image)

path_dataset = databricks.air.data.UCVolumeDataset("/Volumes/my-catalog/my-schema/my-volume/images")
dataset = ImageDataset(path_dataset)
loader = databricks.air.data.DataLoader(dataset, batch_size=64)
```

Two requirements when scaling out:

- **Always use `databricks.air.data.DataLoader` for multi-epoch training.** It forces `persistent_workers=True` when `num_workers > 0`, so each worker's in-memory cache-eviction tracker survives across epochs. The stock PyTorch `DataLoader` re-forks workers every epoch by default, which leaks the shared cache directory until it fills.
- **All ranks must pass the same `num_workers`.** `databricks.air.data.UCVolumeDataset` partitions files using a global stride across `world_size × num_workers` slots. Mismatched values cause files to be duplicated or skipped across ranks.

When `torch.distributed` is initialized, `databricks.air.data.UCVolumeDataset` reads the rank at iteration time and partitions files across ranks automatically, so you do not need a `DistributedSampler` for file-based volume data.
