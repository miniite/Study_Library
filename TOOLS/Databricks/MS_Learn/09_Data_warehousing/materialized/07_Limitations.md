---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/07_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - Limitations

[← Understand the costs of a materialized view](<06_Understand_the_costs_of_a_material.md>) · [overview ↑](<_index.md>) · section 7/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- For compute options and workspace requirements, see [Requirements for standalone pipelines](<../compute.md>).
- For incremental refresh requirements, see [Incremental refresh for materialized views](<../../07_Data_Engineering/incremental_refresh/_index.md>).
- Materialized views do not support identity columns or surrogate keys.
- If a materialized view uses a sum aggregate over a `NULL`-able column and only `NULL` values remain in that column, the materialized views resultant aggregate value is zero instead of `NULL`.
- You cannot read a [change data feed](<../../21_Tables/change_data_feed/_index.md>) from a materialized view, unless you enable the change data feed on each materialized view that you need it on. See [Read a change data feed from a materialized view](<../../07_Data_Engineering/cdc_advanced/_index.md>) (Beta).
- Time travel queries are not supported on materialized views.
- The underlying files supporting materialized views might include data from upstream tables (including possible personally identifiable information) that do not appear in the materialized view definition. This data is automatically added to the underlying storage to support incremental refreshing of materialized views. Because the underlying files of a materialized view might risk exposing data from upstream tables not part of the materialized view schema, Databricks recommends not sharing the underlying storage with untrusted downstream consumers. For example, suppose the definition of a materialized view includes a `COUNT(DISTINCT field_a)` clause. Even though the materialized view definition only includes the aggregate `COUNT DISTINCT` clause, the underlying files contain a list of the actual values of `field_a`.
- You might incur some serverless compute charges, even when using these features on dedicated compute.

- If you need to use an Azure Private Link connection with your materialized view, contact your Databricks representative.

## Access materialized views from external clients

To access materialized views from external Delta Lake or Iceberg clients that don't support open APIs, you can use [Compatibility Mode](<../../06_Data_guides/compatibility_mode/_index.md>). Compatibility Mode creates a read-only version of your materialized view that can be accessed by any Delta Lake or Iceberg client.

## Additional resources

- [Configure standalone materialized views](<../materialized_configure.md>)
- [Monitor standalone materialized views](<../materialized_monitor/_index.md>)
- [Use standalone streaming tables](<../streaming/_index.md>)
