---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/on_demand_features/05_Notebook_examples_On_demand_featur"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# On-demand feature computation - Notebook examples: On-demand features

[← Log the model and register it to Unity Catalog](<04_Log_the_model_and_register_it_to_U.md>) · [overview ↑](<_index.md>) · section 5/5 of [On-demand feature computation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Compute on-demand features at inference time in Databricks Feature Store using Python UDFs governed by Unity Catalog, for both training and real-time serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following notebook shows an example of how to train and score a model that uses an on-demand feature.

#### Basic on-demand features demo notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/on-demand-basic-demo.html)

The following notebook shows an example of a restaurant recommendation model. The restaurant's location is looked up from a Databricks online table. The user's current location is sent as part of the scoring request. The model uses an on-demand feature to compute the real-time distance from the user to the restaurant. That distance is then used as an input to the model.

#### Restaurant recommendation on-demand features using online tables demo notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/on-demand-restaurant-recommendation-demo-online-tables.html)
