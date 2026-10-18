---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/cli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Databricks CLI with AI Runtime

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Databricks CLI to submit and manage AI Runtime GPU training workloads from your local machine with YAML configurations and MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Databricks CLI commands for AI Runtime are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin must enable the AI Runtime preview before you can submit workloads. See  [Requirements](<overview.md#requirements>).

The `databricks air` CLI runs single-node and multi-node GPU workloads on [AI Runtime](<overview.md>), the on-demand serverless GPU compute platform. Define a workload's compute, environment, and command in YAML, then submit it with `databricks air run`.

AI Runtime handles GPU provisioning and environment setup and provides run status, logs, system metrics, and MLflow tracking. The YAML and CLI workflow works naturally with coding agents, which can define, submit, and monitor workloads.

Use the CLI to:

- Develop and iterate on Python applications from your local environment.
- Define repeatable single-node or multi-node workloads in YAML files that you can source control.
- Submit and manage workloads from a terminal or automated development workflow.

Typical workloads include LLM fine-tuning and post-training, distributed training, batch inference, Ray applications, and hyperparameter search.

To submit a workload, follow the [quickstart](<quickstart.md>).

The Databricks CLI commands for AI Runtime meet the same compliance standards as AI Runtime workloads. For the supported standards and exceptions, see [compliance security profile](<../26_Security_compliance/security_profile.md>).

Note

The `databricks air` commands and workload configuration differ from the legacy Python-based `air` CLI in the `databricks-air` package. See [Python CLI migration](<air_commands.md#python-cli-migration>).

## Explore runnable examples

The [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook) contains runnable Databricks CLI workloads for model training, fine-tuning, batch inference, Ray, and hyperparameter search. Each recipe includes a workload YAML file, source code, and instructions for running it.

## How a workload runs

You provide a workload YAML file, application code when needed, and the command that starts your application. When you submit a workload:

1. The workload definition is validated against the supported schema and configuration constraints.
2. If `code_source` is configured, the selected code is packaged as a snapshot and uploaded.
3. The requested GPU compute and environment are prepared on each node.
4. The command provided in the workload YAML runs on each node.

The submission returns a Job Run ID that identifies the workload. Use it to check status, inspect logs and configuration, or cancel the workload. You can also view the Jobs run page and MLflow experiment for execution details, system metrics, logs, and artifacts.

This workflow provides managed GPU provisioning, reproducible environment setup, and built-in observability without requiring you to configure or maintain GPU infrastructure.

## Workload configuration

A workload YAML file describes the following components:

- **Experiment**: The MLflow experiment and run that track the workload.
- **Environment**: The managed environment, dependencies, or [custom Docker image](<docker_images/_index.md>) to use.
- **Compute**: The accelerator type and number of accelerators to provision.
- **Code source**: An optional snapshot of application code to make available to the workload.
- **Command**: The shell command that starts your application.
- **Runtime settings**: Options such as retries, timeouts, environment variables, secrets, and permissions.

For configuration fields and examples, see [Workload YAML reference](<yaml_config/_index.md>).

## Upload application code

Use `code_source` to upload application files with a workload. AI Runtime makes the uploaded directory available on every node and sets `$CODE_SOURCE_PATH` to its location. For example, the following command runs `train.py` from the uploaded directory:

```yaml
command: python "$CODE_SOURCE_PATH/train.py"
```

You can upload the current working tree or select a Git branch or commit. For a complete example, see the [quickstart](<quickstart.md>).

## Develop and manage workloads

Development typically follows this process:

1. Develop the application code and workload YAML locally.
2. Validate the YAML locally with `databricks air run --file <file> --dry-run`.
3. Submit the workload with `databricks air run --file <file>`. Add `--watch` to stream logs until the run finishes.
4. Use `databricks air get`, `databricks air list`, and `databricks air logs` to inspect workloads and logs.
5. Optionally stop a running workload with `databricks air cancel`.

For all commands and flags, see [`air` command group](<air_commands.md>).

For scheduled runs, multi-task workflows, or promotion across environments, you can use `databricks air convert-to-dabs` as a starting point for a bundle. See [Schedule GPU workloads and compose tasks](<productionizing_training_workloads/_index.md>).

## Track workloads with MLflow

Each submitted workload is represented by a Databricks job run and tracked through an MLflow experiment:

- **Databricks job run**: Shows the workload status, execution attempts, and output on the Jobs run page.
- **MLflow experiment**: Contains the MLflow runs with automatically captured system metrics, workload configuration, and logs. Your application can also use the MLflow APIs to log custom parameters, metrics, and artifacts.

Use the Job Run ID with commands such as `databricks air get`, `databricks air logs`, and `databricks air cancel`. See [Experiment tracking and observability](<tracking_observability/_index.md>).

## Run single-node and distributed workloads

AI Runtime runs the configured command once on each provisioned node. For a distributed workload, it provides coordination variables such as `NUM_NODES`, `NODE_RANK`, `LOCAL_WORLD_SIZE`, `MASTER_ADDR`, and `MASTER_PORT`.

This execution model is framework-independent. Your command must start and configure the distributed framework, for example by invoking `torchrun`, a Ray bootstrap script, or another framework launcher. For complete workloads, see the [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook).

## Use an AI agent

The [`databricks-ai-runtime` agent skill](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-ai-runtime) provides instructions that help AI agents, such as Claude Code, Cursor, and Codex, work with AI Runtime through the Databricks CLI. Use it to create workload YAML, submit GPU training jobs, check run status, stream logs, and cancel runs. It also includes guidance for custom Docker images.

After installing the Databricks CLI and configuring authentication, run the following command:

```bash
databricks aitools install --skills-only --skills databricks-ai-runtime
```

Follow the prompts to choose your AI agent and installation scope. For installation options, see [`aitools` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/aitools-commands).

## Additional resources

- [Workload YAML reference](<yaml_config/_index.md>)
- [`air` command group](<air_commands.md>)
- [Set up your environment](<environment/_index.md>)
- [Load data on AI Runtime](<dataloading.md>)
- [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook)
- [AI Runtime examples](<examples.md>)
