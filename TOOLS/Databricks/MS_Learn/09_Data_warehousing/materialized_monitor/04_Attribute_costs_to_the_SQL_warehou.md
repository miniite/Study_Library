---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized_monitor/04_Attribute_costs_to_the_SQL_warehou"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor standalone materialized views - Attribute costs to the SQL warehouse with custom tags

[← Troubleshoot a failed refresh](<03_Troubleshoot_a_failed_refresh.md>) · [overview ↑](<_index.md>) · section 4/4 of [Monitor standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Monitor standalone materialized views: view refresh status and history in Catalog Explorer, query the event log, and troubleshoot failed refreshes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two ways tags relate to the billing records for a materialized view or streaming table, and they serve different purposes:

- **Warehouse tags** are inherited automatically from the SQL warehouse and propagate to the `custom_tags` column of `system.billing.usage`. Use these to attribute the cost of materialized view/streaming table refreshes back to the source SQL warehouse. This requires no manual joins.
- **Object-level tags** added to a materialized view or streaming table in Catalog Explorer attribute cost to the individual table, so you can group spend by a dimension you define on the object itself, such as team, project, or cost center. These tags are *not* automatically appended to billing records. To use them for cost attribution, manually join them from the `table_tags` system table, as described in [Join object-level tags manually](#join-object-level-tags-manually).

### Automatic warehouse tag propagation

A materialized view or streaming table in Databricks SQL runs on a serverless pipeline behind the scenes. That pipeline automatically picks up the custom tags from the enclosing warehouse that executes the statement, so refreshes get attributed the same way any other SQL statement would, with no extra joins needed to trace costs back to a warehouse. These tags show up directly in the `custom_tags` column of `system.billing.usage`.

Note

Warehouse tag propagation applies only to materialized views and streaming tables whose statements run from a SQL warehouse. Standalone materialized views and streaming tables created and refreshed with Python run on serverless general compute rather than a SQL warehouse, so there is no enclosing warehouse to inherit tags from. See [Use Python with standalone pipelines](<../using_python/_index.md>).

Which warehouse's tags apply depends on how the refresh is triggered:

- **DDL refreshes** inherit the tags of the warehouse that executed the DDL statement (the `CREATE` or `CREATE OR REPLACE` defining the materialized view/streaming table).
- **Ad-hoc refreshes and refreshes triggered by a Lakeflow Jobs SQL task** inherit the tags of the warehouse that runs that refresh.

If a serverless usage policy and the warehouse tags define the same tag key, the usage policy tag wins. This matches the conflict-resolution behavior of serverless jobs.

To retag an existing materialized view or streaming table, run `CREATE OR REPLACE` (or `CREATE OR REFRESH`) from the warehouse whose tags you want to use. Scheduled refreshes pick up those tags.

Materialized views and Streaming tables created in Databricks SQL show up in billing with `billing_origin_product` set to `SQL` and a populated `usage_metadata.dlt_pipeline_id`. The following query pulls inherited warehouse tags and DBU usage for these records over the last 30 days:

```sql
SELECT
  usage_metadata.dlt_pipeline_id,
  custom_tags,
  SUM(usage_quantity) AS dbus
FROM system.billing.usage
WHERE billing_origin_product = 'SQL'
  AND usage_metadata.dlt_pipeline_id IS NOT NULL
  AND usage_date >= DATEADD(day, -30, current_date)
GROUP BY ALL
ORDER BY dbus DESC;
```

### Join object-level tags manually

Tags added to a materialized view (or streaming table) in Catalog Explorer are not automatically appended to billing records, but you can manually join them to your billing information in a query.

After you have added tags to each materialized view (or streaming table) with Catalog Explorer, you can monitor the costs of materialized views by joining the [`table_tags`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/table_tags) and [`billing`](<../../25_Administration/billing/_index.md>) system tables. This is a sample query to retrieve billing records for all materialized views and streaming tables created with Databricks SQL and append table-level tags:

```sql
SELECT
  u.*,
  tag_info.tags
FROM
  system.billing.usage u
LEFT JOIN (
  SELECT
    t.catalog_name,
    t.schema_name,
    t.table_name,
    collect_list(named_struct('tag_name', t.tag_name, 'tag_value', t.tag_value)) AS tags
  FROM
    main.information_schema.table_tags t
  GROUP BY
    t.catalog_name,
    t.schema_name,
    t.table_name
) tag_info
  ON tag_info.catalog_name = u.usage_metadata.uc_table_catalog
  AND tag_info.schema_name = u.usage_metadata.uc_table_schema
  AND tag_info.table_name = u.usage_metadata.uc_table_name
  WHERE usage_metadata.uc_table_name is not null;
```

You can use this same idea to join column tags from the `column_tags` table instead.
