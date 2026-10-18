---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/build_eval_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Building MLflow evaluation datasets

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset)

<!-- explainer:start -->
> **From Microsoft Learn** - Build MLflow evaluation datasets for your agents using various methods, including from traces, from scratch, from existing data, or synthetic generation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To systematically test and improve an agent, you use an evaluation dataset. An evaluation dataset is a selected set of example inputs, either labeled (with known expected outputs) or unlabeled (without ground-truth answers). Evaluation datasets help you improve your app's performance in the following ways:

- Improve quality by testing fixes against known problematic examples from production.
- Prevent regressions. Create a "golden set" of examples that must always work correctly.
- Compare app versions. Test different prompts, models, or app logic against the same data.
- Target specific features. Build specialized datasets for safety, domain knowledge, or edge cases.
- Validate the app across different environments as part of LLMOps.

MLflow evaluation datasets are stored in Unity Catalog, which provides built-in versioning, lineage, sharing, and governance.

## Sections (read in order)

1. [Requirements + Data sources for evaluation datasets](<01_Requirements_Data_sources_for_eval.md>)
2. [Create a dataset using the UI](<02_Create_a_dataset_using_the_UI.md>)
3. [Create a dataset using the SDK](<03_Create_a_dataset_using_the_SDK.md>)
4. [Update existing datasets](<04_Update_existing_datasets.md>)
