---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/materialization/05_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset materialization in AI/BI dashboards - Frequently asked questions

[← Limitations](<04_Limitations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Dataset materialization in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Enable dataset materialization for AI/BI dashboards to pre-compute and store dataset results, so dashboards render faster with fewer warehouse queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following questions cover dataset materialization behavior, refreshes, and permissions.

### Does materialization change my metrics or results?

Materialization preserves the dataset's query logic, but its data reflects the latest successful refresh. For local metric views, measures are computed at query time against the materialized data. See [What gets materialized](#how-it-works).

### What happens if a materialization is not ready or not available?

If a materialization is not ready or not available at query time, the query returns an error instead of querying live data. Wait for the materialization to finish, then rerun the query.

### Where is the materialized data stored?

Azure Databricks stores the materialized data in managed, internal storage scoped to your published dashboard. There is nothing for you to publish to Unity Catalog, and no schema or storage to manage. Access continues to follow your dashboard and underlying data permissions.

### How often does the materialized data refresh?

Materialized data refreshes on the dashboard's refresh schedule. See [Set a refresh schedule](#schedule).

### What compute does materialization use?

Initial creation and refreshes both run on serverless Lakeflow pipelines managed by Azure Databricks. This is why serverless compute must be enabled in the workspace.

### Does materialization affect permissions?

No. Materialization does not grant additional access to data. Access still follows the dashboard's sharing configuration and the permissions used to publish it.

### What happens when I republish?

Existing materializations can be reused when the same user republishes an unchanged dataset. See [Reuse and cleanup](#reuse-cleanup). Turn on the **Materialize datasets** option on each publish.

## Additional resources

- [Materialization for metric views](<../../27_Unity_Catalog/materialization/_index.md>)
- [Dataset optimization and caching](<../caching.md>)
- [Data modeling in AI/BI dashboards](<../data_modeling.md>)
