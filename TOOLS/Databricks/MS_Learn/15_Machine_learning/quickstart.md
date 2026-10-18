---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks CLI quickstart for AI Runtime

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Databricks CLI to submit your first AI Runtime GPU workload, run local Python code, and inspect the run.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/quickstart](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The Databricks CLI for AI Runtime lets you submit, monitor, and manage serverless GPU workloads from your terminal. This quickstart shows how to configure and run an AI Runtime workload, stream logs, and inspect the run.

## Requirements

- A Azure Databricks workspace with AI Runtime enabled. See  [Requirements](<overview.md#requirements>).
- The latest Databricks CLI, installed and authenticated to your workspace. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and [Authentication for the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication).
- Git installed and available on your `PATH` to run the Python example. The CLI uses Git to package local code.

Confirm that the `air` commands are available in the Databricks CLI:

```bash
databricks air --help
```

Tip

To get help writing your workload config and managing runs, install the `databricks-ai-runtime` skill for your AI agent. See  [Use an AI agent](<cli.md#ai-agent>).

## Run a minimal workload

Create a `workload.yaml` file that requests one A10 GPU and runs `nvidia-smi` to print the GPU name:

```yaml
experiment_name: air-quickstart
compute:
  num_accelerators: 1
  accelerator_type: GPU_1xA10
command: nvidia-smi --query-gpu=name --format=csv,noheader
```

Submit the workload and stream its logs with `databricks air run`:

```bash
databricks air run --file workload.yaml --watch
```

The CLI returns the Job Run ID and a link to the run in your workspace. `--watch` keeps the terminal attached and streams logs until the workload finishes.

```text
Submitting experiment: air-quickstart
Submitted workload with Job Run ID: 783940125630184
View job run at: https://example.cloud.databricks.com/jobs/runs/783940125630184?o=1234567890123456

Monitoring run and streaming logs...
...
Environment setup completed at Thu Oct 1 14:23:45 UTC 2026
NVIDIA A10
```

## Run your own Python code

To upload and run local Python code, create an `air-quickstart` directory with the following files:

```
air-quickstart/
├── workload.yaml
└── main.py
```

Tip

To start from a runnable project instead of creating these files manually, clone the [AI Runtime cookbook repository](https://github.com/databricks-solutions/ai-runtime-cookbook) and change to the CLI getting-started directory:

```bash
git clone https://github.com/databricks-solutions/ai-runtime-cookbook.git
cd ai-runtime-cookbook/getting-started/air-cli
```

Use the following minimal Python code to verify that AI Runtime runs the uploaded code on the GPU:

```python
import torch

print("Hello from Python on AI Runtime")
print(f"GPU: {torch.cuda.get_device_name(0)}")
```

To extend this example, you can replace `main.py` with your own training, batch inference, or other AI application.

Use the following configuration for `workload.yaml`:

```yaml
experiment_name: python-quickstart
environment:
  version: 6
  dependencies:
    - torch==2.11.0
compute:
  num_accelerators: 1
  accelerator_type: GPU_1xH100
code_source:
  root_path: .
command: python "$CODE_SOURCE_PATH/main.py"
```

This configuration uses the following settings and runs `main.py` on one H100 GPU:

- `environment.version` selects [Standard environment version 6](<environment/_index.md>).
- `environment.dependencies` installs PyTorch 2.11.0 into the selected environment.
- `root_path: .` uploads the directory containing `workload.yaml`. At runtime, `$CODE_SOURCE_PATH` points to the uploaded directory.

Submit the workload from the directory that contains `workload.yaml`:

```bash
databricks air run --file workload.yaml --watch
```

The streamed logs include:

```text
...
Hello from Python on AI Runtime
GPU: NVIDIA H100 80GB HBM3
```

To run complete training, fine-tuning, batch inference, and Ray workloads, clone the [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook) and run a recipe.

To configure environments, code sources, compute, and other workload settings, see [Workload YAML reference](<yaml_config/_index.md>).

## Inspect a run

The CLI prints the Job Run ID when you submit the workload. Use it to inspect the run:

```bash
databricks air get <job-run-id>
```

`databricks air get` shows the run status, configuration, and timing. It also links to the Job run and, when available, the MLflow run.

To stream logs after submission or resume an interrupted stream, run:

```bash
databricks air logs <job-run-id>
```

The CLI also provides commands to list and inspect runs, stream logs, and cancel active runs. See the [`air` command reference](<air_commands.md>).

## Reference

- [Workload YAML reference](<yaml_config/_index.md>): Find workload configuration fields and examples.
- [`air` command reference](<air_commands.md>): Find commands and flags for submitting and managing workloads.

## Additional resources

- [Use the Databricks CLI with AI Runtime](<cli.md>)
- [Set up your environment](<environment/_index.md>)
- [Ray on AI Runtime](<ray/_index.md>)
- [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook)
