---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/materialization/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset materialization in AI/BI dashboards - Limitations

[← Enable dataset materialization](<03_Enable_dataset_materialization.md>) · [Frequently asked questions →](<05_Frequently_asked_questions.md>) · section 4/5 of [Dataset materialization in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Enable dataset materialization for AI/BI dashboards to pre-compute and store dataset results, so dashboards render faster with fewer warehouse queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dataset materialization has the following limitations:

- **Published dashboards only.** Materialization applies to published dashboards. Drafts continue to query live data.
- **No parameterized datasets.** Datasets that define parameters cannot be materialized. If you opt a parameterized dataset into materialization, Azure Databricks reports it as failed rather than materializing it.
- **Refresh follows the dashboard schedule only.** There is no separate per-dataset refresh schedule. Materialization refreshes on your dashboard's scheduled-refresh cadence.
- **Serverless required.** Initial creation and refreshes run on serverless Lakeflow pipelines, so the workspace must have serverless compute enabled.
- **Protected data is not served from materializations.** Materialization cannot be created for source data protected by row-level security, column masks, or attribute-based access control (ABAC) policies. If row-level security is added to a source table after materialization is created, subsequent queries against the metric view bypass the materialization and run against the source data.
- **Share data permissions required.** You can enable materialization only when you publish with shared data permissions. You cannot enable it when you publish with individual data permissions.
