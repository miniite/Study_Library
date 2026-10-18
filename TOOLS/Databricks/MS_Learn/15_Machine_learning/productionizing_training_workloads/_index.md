---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/productionizing_training_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule GPU workloads and compose tasks

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads)

<!-- explainer:start -->
> **From Microsoft Learn** - Schedule GPU workloads with Declarative Automation Bundles and compose a multi-task job that prepares data on CPU compute before running training on serverless GPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must enable the AI Runtime preview from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Use [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) to schedule an AI Runtime GPU workload and combine it with other work, such as upstream data preparation. Define the workload and its schedule in YAML, then deploy them as a job. For a training pipeline, run preprocessing on CPU compute and start GPU training after the data is ready.

This guide starts with a workload that prints "Hello world", then builds a scheduled preprocessing and training pipeline. If you already have an AI Runtime workload YAML, see [Convert an AI Runtime workload to a bundle](<../convert_workload_to_bundle.md>).

## Sections (read in order)

1. [How it works](<01_How_it_works.md>)
2. [Hello world example with `ai_runtime_task`](<02_Hello_world_example_with_ai_runtim.md>)
3. [More complex example: Schedule a preprocessing and training pipeline](<03_More_complex_example_Schedule_a_pr.md>)
4. [Additional resources](<04_Additional_resources.md>)
