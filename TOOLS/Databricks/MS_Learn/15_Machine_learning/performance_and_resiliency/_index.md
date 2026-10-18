---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/performance_and_resiliency"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve training performance and resiliency on AI Runtime

**Learn page, split into 4 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency)

<!-- explainer:start -->
> **From Microsoft Learn** - Code patterns for fast, fault-tolerant training on AI Runtime: overlapped data loading, distributed checkpointing, recovery, and pipeline resumption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/performance-and-resiliency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

As a job scales to more GPUs, the probability of hardware and software failure increases. This page covers strategies to make your training runs faster and more fault-tolerant:

- [Load data efficiently so GPUs aren't idle](#data-loading).
- [Checkpoint model and optimizer state efficiently to Unity Catalog volumes](#uc-checkpoints).
- [Recover automatically after an interruption](#auto-recovery).
- [Checkpoint the data pipeline so a resumed run continues to train on the correct data](#data-checkpointing).

With these patterns, checkpointing your model is inexpensive, so you can checkpoint frequently, resume cheaply, and improve the effective compute of your GPUs.

Note

`databricks.air.data.UCVolumeDataset`, `databricks.air.data.DataLoader`, `databricks.air.data.UCVolumeWriter`, and `databricks.air.data.UCVolumeReader` come from the `databricks-sdk-air` package. Install it with the `data` extra, which also pulls in a compatible `torch`:

```python
%pip install "databricks-sdk-air[data]"
```

## Sections (read in order)

1. [Load data efficiently to minimize idle GPU time](<01_Load_data_efficiently_to_minimize.md>)
2. [Checkpoint with Distributed Checkpoint (DCP)](<02_Checkpoint_with_Distributed_Checkp.md>)
3. [Recover automatically from the most recent valid checkpoint](<03_Recover_automatically_from_the_mos.md>)
4. [Checkpoint the data pipeline](<04_Checkpoint_the_data_pipeline.md>)
