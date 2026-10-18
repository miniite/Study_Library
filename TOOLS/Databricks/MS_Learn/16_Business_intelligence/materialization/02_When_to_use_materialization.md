---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/materialization/02_When_to_use_materialization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset materialization in AI/BI dashboards - When to use materialization

[← What gets materialized](<01_What_gets_materialized.md>) · [Enable dataset materialization →](<03_Enable_dataset_materialization.md>) · section 2/5 of [Dataset materialization in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Enable dataset materialization for AI/BI dashboards to pre-compute and store dataset results, so dashboards render faster with fewer warehouse queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Materialization is not always the right lever for performance. The benefit comes from replacing repeated, full recomputation of a dataset (scanning and joining) with reads against a pre-computed table. Materialize a dataset when one or more of the following apply:

- **Heavily interactive dashboards.** The dashboard has many filters, cross-filtering, or drill-downs. Without materialization, every interaction reruns the dataset query, so pre-computing those datasets pays off repeatedly in a session.
- **Expensive datasets.** The dataset is built on multi-table joins, heavy views or common table expressions (CTEs), window functions, or unions across many tables.
- **Selective filters on large tables.** The dataset selects a small subset, such as one region or the last 7 days out of billions of rows. Materialization stores only the small subset.
- **Tolerance for scheduled freshness.** The data only needs to be as fresh as the dashboard's refresh schedule, such as hourly or daily, rather than real time.

For small datasets or dashboards that are rarely loaded, the live query is often fast enough, and materialization might not be worth the cost. Because materialization is opt-in per publish and per dataset, you can apply it only where it pays off.

## Requirements

- Access to an AI/BI dashboard.
- The dashboard is published with the **Share data permissions** option. Materialization is not supported for dashboards published with individual data permissions. See [What are shared data permissions?](<../share/_index.md>).
- Serverless compute enabled in the workspace. Initial creation and refreshes run on serverless Lakeflow pipelines. See [Set up serverless SQL warehouses](<../../25_Administration/serverless.md>).
- CAN USE permission on a SQL warehouse running Databricks Runtime 17.3 and above.
