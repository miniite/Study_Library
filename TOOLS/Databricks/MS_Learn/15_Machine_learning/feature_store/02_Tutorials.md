---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_store/02_Tutorials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Feature Store - Tutorials

[← Conceptual overview + Choose an authoring strategy](<01_Conceptual_overview_Choose_an_auth.md>) · [Supported data types →](<03_Supported_data_types.md>) · section 2/3 of [Databricks Feature Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Databricks Feature Store is a central registry for ML features in Unity Catalog, providing governance, lineage, point-in-time joins, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Tutorial | Description |
| --- | --- |
| [Example notebooks to get started](<../feature_tables_uc/08_Delete_a_feature_table_in_Unity_Ca.md#example-notebooks>) | **Basic notebook**. Shows how to create a feature table, use it to train a model, and run batch scoring using automatic feature lookup. Also shows the Feature Engineering UI to search for features and view lineage. **Taxi example notebook**. Shows the process of creating features, updating them, and using them for model training and batch inference. |
| [Example: Deploy and query a feature serving endpoint](<../feature_serving_tutorial.md>) | Tutorial and example notebook showing how to deploy and query a feature serving endpoint. |
| [Example: use features with structured RAG applications](<../rag.md>) | Tutorial showing how to use Databricks online tables and feature serving endpoints for retrieval augmented generation (RAG) applications. |

## Requirements

To use Databricks Feature Store, your workspace must be enabled for Unity Catalog. If your workspace is not enabled for Unity Catalog, see [Workspace Feature Store (deprecated)](<../workspace_feature_store.md>).
