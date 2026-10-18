---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/build_eval_dataset/01_Requirements_Data_sources_for_eval"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Building MLflow evaluation datasets - Requirements + Data sources for evaluation datasets

[← overview](<_index.md>) · [Create a dataset using the UI →](<02_Create_a_dataset_using_the_UI.md>) · section 1/4 of [Building MLflow evaluation datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Build MLflow evaluation datasets for your agents using various methods, including from traces, from scratch, from existing data, or synthetic generation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- To create an evaluation dataset, you must have `CREATE TABLE` permissions on a Unity Catalog schema.
- An evaluation dataset is attached to an MLflow experiment. If you do not already have an experiment, see [Create an MLflow Experiment](<../agent_observability_and_quality.md>) to create one.

You can use any of the following to create an evaluation dataset:

- Existing traces. If you have already captured traces from an agent, you can use them to create an evaluation dataset based on real-world scenarios.
- An existing dataset, or directly entered examples. This option is useful for quick prototyping or for targeted testing of specific features.
- Synthetic data. Databricks can automatically generate a representative evaluation set from your documents, allowing you to quickly evaluate your agent with good coverage of test cases.

This page describes how to create an MLflow evaluation dataset. You can also use other types of datasets, such as Pandas DataFrames or a list of dictionaries. See [MLflow evaluation examples for GenAI](<../eval_examples/_index.md>) for examples.
