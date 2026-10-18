---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/cost_management/04_Cost_optimization_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Store cost management - Cost optimization best practices

[← Monitor usage and costs](<03_Monitor_usage_and_costs.md>) · [overview ↑](<_index.md>) · section 4/4 of [Feature Store cost management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how Feature Store charges for materialization, feature serving, and online stores, and how to monitor and optimize those costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Group features into shared materialization pipelines**: Features that share an offline destination, online destination, and trigger can materialize together in a single pipeline, which reduces the number of pipelines you pay for.
- **Reuse online stores**: You can publish multiple feature tables to a single online store. For development, testing, and training, share one online store across projects rather than creating separate stores.
- **Right-size online store capacity**: Start with a small capacity unit for testing and scale up or down based on performance and cost.
- **Delete resources that are not in use**: Online stores continuously incur costs. Delete online stores and materialization pipelines that are no longer needed.
- **Choose an appropriate materialization trigger**: Less frequent scheduled triggers cost less than continuous or frequent re-materialization. Match the trigger to how fresh your features need to be.

## Additional resources

- [Managed services pricing](https://www.databricks.com/product/pricing/managed-services) (feature materialization)
- [Model Serving pricing](https://www.databricks.com/product/pricing/model-serving) (feature serving endpoints)
- [Lakebase pricing](https://www.databricks.com/product/pricing/lakebase) (online stores)
- [Billable usage system table reference](<../../25_Administration/billing/_index.md>)
- Contact your Azure Databricks account team for guidance on forecasting usage for your workloads.
