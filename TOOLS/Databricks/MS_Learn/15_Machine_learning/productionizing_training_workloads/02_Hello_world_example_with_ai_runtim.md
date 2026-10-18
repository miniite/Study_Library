---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/productionizing_training_workloads/02_Hello_world_example_with_ai_runtim"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule GPU workloads and compose tasks - Hello world example with `ai_runtime_task`

[← How it works](<01_How_it_works.md>) · [More complex example: Schedule a preprocessing and training pipeline →](<03_More_complex_example_Schedule_a_pr.md>) · section 2/4 of [Schedule GPU workloads and compose tasks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Schedule GPU workloads with Declarative Automation Bundles and compose a multi-task job that prepares data on CPU compute before running training on serverless GPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/productionizing-training-workloads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example runs a shell command on one A10 GPU.

1. Create a directory for the bundle. In that directory, create `command.sh` with the following contents:

   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   echo "Hello world"
   ```
2. Create `databricks.yml` in the same directory:

   ```yaml
   bundle:
     name: hello-ai-runtime

   resources:
     jobs:
       hello:
         name: hello-ai-runtime
         tasks:
           - task_key: hello
             environment_key: default
             ai_runtime_task:
               experiment: hello-ai-runtime
               deployments:
                 - command_path: ${workspace.file_path}/command.sh
                   compute:
                     accelerator_type: GPU_1xA10
                     accelerator_count: 1
         environments:
           - environment_key: default
             spec:
               environment_version: '6'

   targets:
     dev:
       mode: development
       default: true
   ```
3. From the bundle directory, validate, deploy, and run the job:

   ```bash
   databricks bundle validate --target dev
   databricks bundle deploy --target dev
   databricks bundle run hello --target dev
   ```
4. Open the run URL printed by the CLI and view the `hello` task's output. It contains `Hello world`. The run also appears in the `hello-ai-runtime` MLflow experiment.
