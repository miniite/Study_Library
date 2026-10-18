---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray/05_Migrate_an_existing_Ray_workload"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ray on AI Runtime - Migrate an existing Ray workload

[← Work with data and Databricks features](<04_Work_with_data_and_Databricks_feat.md>) · [overview ↑](<_index.md>) · section 5/5 of [Ray on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Run Ray workloads on AI Runtime from notebooks or the CLI, with examples for training, batch inference, data processing, and tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Migrating a self-managed Ray workload involves replacing its infrastructure configuration and service integrations with the AI Runtime execution model.

### Assess your workload

Before migrating, review the [limitations](#limitations). Confirm that the workload can run on a fixed-size cluster with one accelerator type.

### Migrate the workload

To migrate a self-managed Ray workload:

1. Choose a notebook for interactive, single-node development or the Databricks CLI for single-node or multi-node jobs.
2. Map the existing cluster resources to an AI Runtime accelerator type and accelerator count. See  [Hardware options](<../overview.md#hardware-options>).
3. Replace the existing cluster startup with `ray_init()` in a notebook or the documented head and worker bootstrap in a Databricks CLI workload.
4. Declare the workload's Python dependencies and update its data, checkpoint, model, and output paths.
5. Validate the workload on the smallest applicable configuration. Confirm its data access, resource requests, and outputs before testing the intended fixed topology.

## Limitations

Ray on AI Runtime has the following limitations:

- The Ray cluster has a fixed node count for the duration of a workload. Ray cluster autoscaling is not supported.
- All nodes in a workload use the same `accelerator_type`. A Ray cluster cannot contain separate CPU-only and GPU worker groups or scale CPU and GPU capacity independently.
- A notebook starts Ray on its attached single node. Use the Databricks CLI for a multi-node Ray cluster.
- Ray dashboard access through the Databricks driver proxy is currently available only for notebook workloads.

Tip

If CPU preparation and GPU processing can run as separate stages, use a multi-task Lakeflow Job and pass data between the tasks through a Unity Catalog volume.
