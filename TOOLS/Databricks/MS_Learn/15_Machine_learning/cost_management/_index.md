---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/cost_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Store cost management

**Learn page, split into 4 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Feature Store charges for materialization, feature serving, and online stores, and how to monitor and optimize those costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how Azure Databricks Feature Store charges for compute and how to monitor and optimize those costs. Feature Store is billed at cost: you pay for the underlying serverless compute, online store, and serving infrastructure with no premium on top.

- **Feature materialization** runs as serverless compute and appears in billing under the `FEATURE_STORE` product, billed at the same rate as serverless jobs and Lakeflow pipelines.
- **Feature serving endpoints** are billed against the Model Serving SKU.
- **Online stores** are billed against Lakebase compute, based on capacity unit (CU) and replica counts.

## Sections (read in order)

1. [How Feature Store is billed](<01_How_Feature_Store_is_billed.md>)
2. [Attribute costs with tags and serverless usage policies](<02_Attribute_costs_with_tags_and_serv.md>)
3. [Monitor usage and costs](<03_Monitor_usage_and_costs.md>)
4. [Cost optimization best practices](<04_Cost_optimization_best_practices.md>)
