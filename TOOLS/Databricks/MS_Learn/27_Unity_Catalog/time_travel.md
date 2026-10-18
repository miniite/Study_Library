---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/time_travel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/time-travel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Time travel with ABAC policies

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/time-travel)

<!-- explainer:start -->
> **From Microsoft Learn** - Use time travel to query historical table data with ABAC policies in Unity Catalog, including requirements, policy behavior, and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/time-travel](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/time-travel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Time travel on tables with ABAC policies is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use this feature, enable the **Time Travel on UC Managed Tables with Attribute-Based Access Controls** preview. Queries on standard compute require Databricks Runtime 19 or above; serverless compute is also supported.

[Time travel](<../21_Tables/history/03_Time_travel.md#time-travel>) lets you query historical table data using a specific timestamp or a version number from the Delta Lake transaction log.

Starting in Databricks Runtime 19, time travel queries on qualifying tables enforce ABAC row filter and column mask policies. SQL queries can use `TIMESTAMP AS OF`, `VERSION AS OF`, or the `@` syntax in a table identifier, such as `table_name@v1` or `table_name@20240101000000000`. DataFrame queries can use the `timestampAsOf` or `versionAsOf` option.

## Requirements

The table and compute must meet all of the following requirements:

- The query runs on [standard compute](<../18_Compute/standard_overview.md>) using Databricks Runtime 19 or above, or [serverless compute](<../18_Compute/serverless.md>). Queries on [dedicated compute](<../18_Compute/dedicated_overview.md>) aren't supported.
- The table is a Unity Catalog managed Delta table with [catalog commits enabled](<../21_Tables/catalog_commits.md#enable-cmc>), or a managed Iceberg table.
- For managed Delta tables, [column mapping](<../21_Tables/column_mapping.md>) is enabled in both the current table version and the historical version being queried, using the same column mapping mode.

## How time travel works with ABAC policies

For time travel queries that enforce ABAC policies, Azure Databricks reads the requested historical table version and compares its schema with the current table schema. Azure Databricks returns only columns that exist in both schemas, so columns that exist in only the historical or current schema aren't exposed. It then applies the ABAC policies currently defined on the table to the historical data for the querying user.

If a current policy depends on a column that is missing or incompatible in the historical version, the query [fails closed](<policy_evaluation/_index.md>) rather than returning unprotected data.

## Best practices

- Keep column mapping enabled and use the same column mapping mode for every table version that users might query.
- Before you apply or change a policy, verify that each column referenced by the policy exists with a compatible definition in every historical version that users must query.
- Test representative time travel queries after changing the table schema or its policies to confirm the expected columns, row filtering, and masking.

## Limitations

Time travel on tables with [table-level row filters or column masks](<filters_and_masks/_index.md>) isn't supported.
