---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/productionizing_training_workloads/01_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule GPU workloads and compose tasks - How it works

[← overview](<_index.md>) · [Hello world example with `ai_runtime_task` →](<02_Hello_world_example_with_ai_runtim.md>) · section 1/4 of [Schedule GPU workloads and compose tasks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Schedule GPU workloads with Declarative Automation Bundles and compose a multi-task job that prepares data on CPU compute before running training on serverless GPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A **bundle** contains your code and a `databricks.yml` configuration.
- A **job** groups tasks and defines when they run.
- An **`ai_runtime_task`** runs your command on serverless GPU compute.

The `depends_on` field connects tasks into a directed acyclic graph (DAG), and the `schedule` field schedules your job to run on a cadence.

`databricks bundle deploy` uploads the code and creates or updates the job. `databricks bundle run` starts a job run immediately. On each run, AI Runtime provisions the GPU compute, runs your command, and records the run in the named MLflow experiment.

## Requirements

- A workspace in a supported region. See  [Requirements](<../overview.md#requirements>).
- The latest [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install), [authenticated to your workspace](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication). Update an existing installation before using these examples.
- For the preprocessing example, an existing [Unity Catalog volume](<../../06_Data_guides/utility_commands.md#create>). The job's run identity needs `USE CATALOG`, `USE SCHEMA`, `READ VOLUME`, and `WRITE VOLUME` privileges for that volume. See [Privileges for Unity Catalog volumes](<../../06_Data_guides/privileges.md>).
