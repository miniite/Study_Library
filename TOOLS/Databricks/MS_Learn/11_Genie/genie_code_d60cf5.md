---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_code_d60cf5"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/genie-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie Code with AI Runtime

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/genie-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Genie Code in AI Runtime notebooks to develop distributed training code, resolve environment issues, and debug GPU workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/genie-code](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/genie-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Genie Code helps you develop and troubleshoot deep learning workloads in notebooks connected to AI Runtime. It can generate distributed training code, resolve environment and dependency issues, and investigate GPU workload failures.



## Requirements

To use Genie Code with AI Runtime:

- Meet the [requirements for Genie Code agentic capabilities](<genie_code.md#requirements>).
- Have access to AI Runtime in a region that supports both products. See [AI Runtime requirements](<../15_Machine_learning/overview.md#requirements>) and [Genie Code geo availability](<genie_code.md#geo-availability>).
- Connect a notebook to AI Runtime using serverless GPU compute. See [Connect to AI Runtime from a notebook](<../15_Machine_learning/connecting.md>).

## Get started

1. Open a Azure Databricks notebook.
2. Connect the notebook to AI Runtime. See [Connect to AI Runtime from a notebook](<../15_Machine_learning/connecting.md>).
3. Open the Genie Code pane.
4. Describe the workload that you want to develop or the problem that you want to resolve.
5. Review the proposed plan, code changes, and actions before approving them.

   Important

   Genie Code can make mistakes. Review generated code, environment changes, and other proposed actions before running them. Some diagnoses require additional logs or workload context.

## What can Genie Code help with?

### Develop distributed training workloads

Genie Code can generate or update training code for AI Runtime. It can help you select an appropriate PyTorch distributed strategy, use the `@distributed` API from the [Databricks AI Runtime SDK](https://api-docs.databricks.com/python/databricks-sdk-air/index.html) (`databricks.air`), and apply AI Runtime patterns for data loading, checkpointing, and MLflow tracking. For API details and examples, see [Distributed training in notebooks](<../15_Machine_learning/distributed_training/_index.md>).

### Resolve environment and dependency issues

Genie Code can inspect the current environment, distinguish package compatibility failures from code or API changes, and recommend targeted fixes. It can also help you choose between the Databricks AI and Standard environments based on your workload's dependencies. For information about the available environments, see [Set up your environment](<../15_Machine_learning/environment/_index.md>).

### Debug GPU and distributed workloads

Genie Code can use notebook output and available logs to investigate distributed training failures, communication errors, training hangs, and GPU memory problems. It can help identify the original failure and distinguish it from downstream errors on other ranks. For information about viewing distributed training logs, see [Experiment tracking and observability](<../15_Machine_learning/tracking_observability/_index.md>).

## Example prompts

### Develop distributed training workloads

- "Update this notebook to run distributed training on all eight H100 GPUs in AI Runtime."
- "Review this distributed training notebook and fix its use of `@distributed` and MLflow."
- "Migrate this notebook from the serverless\_gpu SDK to the AI Runtime SDK."
- "Adapt this training workload for AI Runtime and explain the important changes."

### Resolve environment and dependency issues

- "This notebook stopped working after I installed a new package. Inspect the environment and determine whether the problem is a dependency issue or a code API change."
- "Should this workload use the Databricks AI or Standard environment? Review its dependencies and recommend an environment before changing anything."
- "Diagnose this package compatibility error and recommend the smallest appropriate change."

### Debug GPU and distributed workloads

- "Analyze this failed distributed training run using the available output from every rank and identify the root cause."
- "Why is this distributed workload hanging? Use the notebook output to recommend the next debugging step."
- "Investigate this GPU memory failure and recommend an evidence-based next step."

## Additional resources

- [Distributed training in notebooks](<../15_Machine_learning/distributed_training/_index.md>)
- [Set up your environment](<../15_Machine_learning/environment/_index.md>)
- [Experiment tracking and observability](<../15_Machine_learning/tracking_observability/_index.md>)
- [Use Genie Code for data science](<ds_agent.md>)
- [Genie Code features and capabilities](<features_capabilities.md>)
