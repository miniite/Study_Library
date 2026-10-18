---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/on_demand_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# On-demand feature computation

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features)

<!-- explainer:start -->
> **From Microsoft Learn** - Compute on-demand features at inference time in Databricks Feature Store using Python UDFs governed by Unity Catalog, for both training and real-time serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Databricks, on-demand features are computed at inference time using Python user-defined functions (UDFs). Use them when feature values are not known ahead of time and depend on request-time inputs.

To use on-demand features, your workspace must be enabled for [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) and you must use Databricks Runtime 13.3 LTS ML or above.

## Sections (read in order)

1. [What are on-demand features? + Workflow](<01_What_are_on_demand_features_Workfl.md>)
2. [Create a Python UDF](<02_Create_a_Python_UDF.md>)
3. [Train a model using on-demand features](<03_Train_a_model_using_on_demand_feat.md>)
4. [Log the model and register it to Unity Catalog](<04_Log_the_model_and_register_it_to_U.md>)
5. [Notebook examples: On-demand features](<05_Notebook_examples_On_demand_featur.md>)
