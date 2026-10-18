---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/materialization/01_What_gets_materialized"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset materialization in AI/BI dashboards - What gets materialized

[← overview](<_index.md>) · [When to use materialization →](<02_When_to_use_materialization.md>) · section 1/5 of [Dataset materialization in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Enable dataset materialization for AI/BI dashboards to pre-compute and store dataset results, so dashboards render faster with fewer warehouse queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Materialization pre-computes and stores dataset data. What gets stored differs between the two dataset types:

- For SQL datasets, the full query result is pre-computed and stored.
- For local metric views, the row-level data model (source data, joins, and filter fields) is stored, while measures are still computed at query time against the pre-computed base.

## Benefits

Dataset materialization provides the following benefits:

- **Faster dashboards without re-modeling.** Expensive joins and source scans run one time on a schedule rather than on every load, which removes the wait viewers experience when a dashboard re-queries large tables.
- **Lower warehouse cost on read.** Pre-computing the base data model avoids repeating the same heavy query for every viewer and every page load, which reduces redundant warehouse usage.
- **No operational overhead.** Azure Databricks creates, stores, and refreshes the materialized data for you. There is no pipeline, schema, or storage to manage.

## Costs

Dataset materialization incurs storage and compute costs:

- **Storage.** You pay for storing the materialized data. Charges depend on the underlying storage used. For an overview of storage in Unity Catalog, see [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).
- **Compute.** Initial creation and refreshes run on serverless Lakeflow pipelines and incur compute charges. See [Lakeflow pipelines pricing](https://www.databricks.com/product/pricing/lakeflow-pipelines).

Weigh these costs against the savings from avoiding repeated source scans and joins. Choose a refresh schedule that balances data freshness with compute costs.
