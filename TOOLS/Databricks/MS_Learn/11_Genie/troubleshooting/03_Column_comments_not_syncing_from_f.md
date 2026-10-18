---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/03_Column_comments_not_syncing_from_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Column comments not syncing from foreign tables

[← Incorrect joins](<02_Incorrect_joins.md>) · [Metric calculation issues →](<04_Metric_calculation_issues.md>) · section 3/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks does not manage the metadata, data, or semantics for writes to foreign tables. Depending on the source table, comments might not be accessible from Azure Databricks. To make comments available, Azure Databricks recommends doing one of the following:

- Edit column metadata in the Genie Agent UI. Edited metadata applies only to the Genie Agent where it is written. See [Edit column metadata](<../tune_quality/04_Build_a_knowledge_store_Manage_kno.md#edit-column-metadata>).
- Create an materialized views on top of federated tables. You can add and edit comments on a materialized view as you would on a managed table. You can reuse this view across multiple Genie Agents. For details about loading data from foreign tables to a materialized view, see  [Load data from foreign tables with materialized views](<../../06_Data_guides/database_federation/_index.md>). To learn more about working with materialized views, see [Materialized views](<../../07_Data_Engineering/materialized_views.md>).
