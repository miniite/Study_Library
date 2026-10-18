---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/06_Data_loading"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - Data loading

[← Full example](<05_Full_example.md>) · [Limitations →](<07_Limitations.md>) · section 6/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Place data loading code inside the `@distributed` function. A dataset can exceed the maximum size allowed by `pickle`, so generating or loading it inside the decorator avoids serialization errors:

```python
from databricks.air import distributed

# Don't do this: loading the dataset outside the function means it's captured
# and pickled with the function, which can raise a pickle error.
# dataset = get_dataset(file_path)

@distributed()
def run_train():
    # Load the dataset inside the decorated function instead.
    dataset = get_dataset(file_path)
    ...
```

For file-based data stored in Unity Catalog volumes, use `UCVolumeDataset` from `databricks.air.data`, which streams files with local caching and partitions them across ranks and workers automatically. To checkpoint distributed training to a volume, use `UCVolumeWriter` and `UCVolumeReader`. See [Load data on AI Runtime](<../dataloading.md>) and [Checkpoint with Distributed Checkpoint (DCP)](<../performance_and_resiliency/_index.md>).
