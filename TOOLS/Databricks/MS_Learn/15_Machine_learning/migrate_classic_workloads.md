---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/migrate_classic_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/migrate-classic-workloads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate classic GPU workloads to serverless

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/migrate-classic-workloads)

<!-- explainer:start -->
> **From Microsoft Learn** - Migrate your classic Databricks runtime GPU workloads to AI Runtime serverless compute with step-by-step guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/migrate-classic-workloads](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/migrate-classic-workloads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are moving an existing deep learning workload from a classic Databricks cluster (with Databricks Runtime ML) to serverless (with AI Runtime), follow these steps:

1. **Replace cluster-dependent code.** Remove any references to Spark-based distributed training (for example, `TorchDistributor`) and replace them with the [`@distributed`](<distributed_training/_index.md>) decorator from the [Databricks AI Runtime SDK](https://api-docs.databricks.com/python/databricks-sdk-air/index.html) (`databricks.air`).
2. **Update data loading.** Replace direct DBFS paths with Unity Catalog volumes paths (`/Volumes/...`). Replace local Spark DataFrame operations with Spark Connect. For streaming file-based data from volumes, use `UCVolumeDataset` from `databricks.air.data`. See [Load data on AI Runtime](<dataloading.md>).
3. **Set up your environment.** Some Databricks Runtime ML pre-installed libraries aren't available on AI Runtime. Set up a serverless GPU environment and install the packages your workload needs with `%pip install`. See [Set up your environment](<environment/_index.md>).
4. **Update checkpoint paths.** Move checkpoints from DBFS or local storage to Unity Catalog volumes (`/Volumes/<catalog>/<schema>/<volume>/...`). For distributed checkpointing, use `UCVolumeWriter` and `UCVolumeReader` from `databricks.air.data`, which stage I/O through local NVMe. See [Checkpoint with Distributed Checkpoint (DCP)](<performance_and_resiliency/_index.md>).
5. **Review your MLflow configuration.** On AI Runtime, the `.distributed()` API creates MLflow runs automatically. To customize the experiment, set it with an absolute path. To resume interrupted runs, set a run name. See [What MLflow provides](<tracking_observability/_index.md>).
6. **Test interactively first.** Validate your workload in an interactive notebook before scheduling it as a job.
