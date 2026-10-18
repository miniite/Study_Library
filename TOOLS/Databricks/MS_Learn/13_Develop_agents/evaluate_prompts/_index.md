---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_prompts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate and compare prompt versions

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to evaluate different prompt versions to identify the most effective ones for your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This guide shows you how to systematically evaluate different prompt versions to identify the most effective ones for your agents. You'll learn to create prompt versions, build evaluation datasets with expected facts, and use MLflow's evaluation framework to compare performance.

All of the code on this page is included in the [example notebook](#example-notebook).

## Sections (read in order)

1. [Prerequisites + Step 1: Configure your environment](<01_Prerequisites_Step_1_Configure_you.md>)
2. [Step 2: Create prompt versions](<02_Step_2_Create_prompt_versions.md>)
3. [Step 3: Create evaluation dataset](<03_Step_3_Create_evaluation_dataset.md>)
4. [Step 4: Create evaluation functions and custom metrics](<04_Step_4_Create_evaluation_functions.md>)
5. [Step 5: Run comparative evaluation](<05_Step_5_Run_comparative_evaluation.md>)
6. [Step 6: Compare results and select best version](<06_Step_6_Compare_results_and_select.md>)
