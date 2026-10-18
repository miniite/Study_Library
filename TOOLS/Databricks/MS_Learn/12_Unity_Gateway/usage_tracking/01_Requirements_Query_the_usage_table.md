---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/usage_tracking/01_Requirements_Query_the_usage_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model usage - Requirements + Query the usage table

[← overview](<_index.md>) · [Built-in usage dashboard →](<02_Built_in_usage_dashboard.md>) · section 1/5 of [Track model usage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to monitor model usage for Unity Gateway services using the usage tracking system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- Unity Catalog enabled for your workspace. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).

## Pricing

Usage tracking is a billed Unity Gateway feature. Azure Databricks charges for the usage that it logs to the `system.ai_gateway.usage` table. See [Unity Gateway pricing](https://www.databricks.com/product/pricing/ai-gateway).

Unity Gateway logs usage data to the `system.ai_gateway.usage` system table. You can view the table in the UI, or query the table from Databricks SQL or a notebook.

Note

Both account and metastore admin roles are required to view or query the `system.ai_gateway.usage` table by default. Admins can [manage access to system tables](<../../25_Administration/system_tables/_index.md>) to control permissions for users, groups, and service principals.

To view the table in the UI, click the usage tracking table link on the model service page to open the table in Catalog Explorer.

To query the table from Databricks SQL or a notebook:

```sql
SELECT * FROM system.ai_gateway.usage;
```

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query the system.ai_gateway.usage table to analyze AI Gateway usage showing request count and total tokens, grouped by endpoint name for the last 7 days.
```
