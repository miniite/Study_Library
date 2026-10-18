---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_federation/06_Refresh_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is query federation? - Refresh metadata

[← Create a foreign catalog](<05_Create_a_foreign_catalog.md>) · [Limitations →](<07_Limitations.md>) · section 6/7 of [What is query federation?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about catalog federation in Databricks Lakehouse Federation and how to use it to query an external Hive metastore, AWS Glue, a legacy internal Databricks Hive metastore, or Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog automatically refreshes metadata for foreign tables at query time. If the external catalog's schema changes, Unity Catalog fetches the latest metadata when the query runs. This behavior keeps the schema current and is optimal for most workloads.

However, Databricks recommends manually refreshing metadata in the following cases:

- To maintain consistency for foreign tables accessed by external engines. Paths that bypass Databricks Runtime don't trigger automatic refreshes, which can result in stale metadata.
- To improve performance for workloads where you want to avoid metadata refresh during query execution. Refreshing metadata proactively allows queries to run faster using cached metadata. This approach is especially useful immediately after creating a foreign catalog because the first query otherwise triggers a full refresh.

### Automate metadata refresh with Lakeflow Jobs

Schedule a periodic metadata refresh using a [Lakeflow Job](<../../07_Data_Engineering/jobs.md>) with the [REFRESH FOREIGN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-foreign) SQL command. For example:

```sql
-- Refresh an entire catalog
REFRESH FOREIGN CATALOG some_catalog;
-- Refresh a specific schema
REFRESH FOREIGN SCHEMA some_catalog.some_schema;
-- Refresh a specific table
REFRESH FOREIGN TABLE some_catalog.some_schema.some_table;
```

Configure the job to run at regular intervals depending on how often you anticipate external schema changes.

## Load data from foreign tables with materialized views

Databricks recommends loading external data using query federation when you are creating materialized views. See [Materialized views](<../../07_Data_Engineering/materialized_views.md>).

When you use query federation, users can reference the federated data as follows:

```sql
CREATE MATERIALIZED VIEW xyz AS SELECT * FROM federated_catalog.federated_schema.federated_table;
```

## View system-generated federated queries

Query federation translates Databricks SQL statements into statements that can be pushed down into the federated data source. To view the generated SQL statement, click the foreign data source scan node on the graph view of [Query Profile](<../../09_Data_warehousing/query_profile/_index.md>), or run the [EXPLAIN FORMATTED](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain) SQL statement. See the **Supported Pushdown** section of each data source's documentation for coverage.
