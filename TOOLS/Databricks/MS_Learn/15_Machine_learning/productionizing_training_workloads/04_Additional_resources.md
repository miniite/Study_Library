---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/productionizing_training_workloads/04_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule GPU workloads and compose tasks - Additional resources

[← More complex example: Schedule a preprocessing and training pipeline](<03_More_complex_example_Schedule_a_pr.md>) · [overview ↑](<_index.md>) · section 4/4 of [Schedule GPU workloads and compose tasks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Schedule GPU workloads with Declarative Automation Bundles and compose a multi-task job that prepares data on CPU compute before running training on serverless GPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Convert an existing AI Runtime workload YAML into a bundle. See [Convert an AI Runtime workload to a bundle](<../convert_workload_to_bundle.md>).
- Configure code packaging, compute, environments, and task parameters. See [Configure AI Runtime bundle tasks](<../configure_bundle_tasks.md>).
- Schedule an existing notebook on GPU. See  [Schedule with the Jobs API and Declarative Automation Bundles](<../connecting.md#jobs-and-dabs>).
- Track training runs. See [Experiment tracking and observability](<../tracking_observability/_index.md>).
- Checkpoint model, optimizer, and data pipeline state. See [Improve training performance and resiliency on AI Runtime](<../performance_and_resiliency/_index.md>).
