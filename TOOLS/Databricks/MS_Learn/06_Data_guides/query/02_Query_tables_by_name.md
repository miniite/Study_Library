---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/query/02_Query_tables_by_name"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query data - Query tables by name

[← What data can you query with Azure Databricks?](<01_What_data_can_you_query_with_Azure.md>) · [Query data by path →](<03_Query_data_by_path.md>) · section 2/4 of [Query data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to query data from the lakehouse and external systems from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/](https://learn.microsoft.com/en-us/azure/databricks/query/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For all data registered as a table, Databricks recommends querying using the table name.

If you're using Unity Catalog, tables use a three-tier namespace with the following format: `<catalog-name>.<schema-name>.<table-name>`.

Without Unity Catalog, table identifiers use the format `<schema-name>.<table-name>`.

Note

Azure Databricks inherits much of its SQL syntax from Apache Spark, which does not differentiate between `SCHEMA` and `DATABASE`.

Querying by table name is supported in all Azure Databricks execution contexts and supported languages.

### SQL

```sql
SELECT * FROM catalog_name.schema_name.table_name
```

### Python

```python
spark.read.table("catalog_name.schema_name.table_name")
```

### Unity Catalog identifier resolution

Databricks recommends using fully-qualified identifiers when queries or workloads interact with database objects stored across multiple schemas or catalogs.

The following table outlines behaviors for partially qualified and unqualified identifiers:

| Identifier pattern | Behavior |
| --- | --- |
| `catalog_name.schema_name.object_name` | Refers to the database object specified by the identifier. |
| `schema_name.object_name` | Refers to the database object associated with the specified `schema_name` and `object_name` in the current catalog. |
| `object_name` | Refers to the database object associated with the specified `object_name` in the current catalog and schema. |

### What is the current catalog and schema?

In interactive compute environments, use `current_catalog()` and `current_schema()` to confirm your current catalog and schema.

All workspaces configured with Unity Catalog have a default catalog set at the workspace level. See [Manage the default catalog](<../default.md>).

The following table describes configurations for Databricks products that might override the workspace default catalog:

| Product | Configuration |
| --- | --- |
| All-purpose or jobs compute | Set the Spark configuration `spark.databricks.sql.initial.catalog.namespace` when configuring compute. |
| Lakeflow pipelines | The catalog and schema specified during pipeline configuration override the workspace defaults for all pipeline logic. |

Note

Default catalog or schema might also be set by JDBC configurations when connecting to external systems or metastores. Contact the administrator responsible for configuring your Databricks compute and integrated systems if you encounter unexpected default behavior.

Use the `USE CATALOG` or `USE SCHEMA` syntax to specify the current catalog or schema for your current session. The current catalog or schema is used when a query or statement uses a partially qualified or unqualified indentifier.

| Statement | Result |
| --- | --- |
| `USE CATALOG catalog_name` | Sets the current catalog using the provided `catalog_name`. Sets the current schema to `default`. |
| `USE SCHEMA schema_name` | Sets the current schema using the provided `schema_name` in the current catalog. |
| `USE SCHEMA catalog_name.schema_name` | Set the current catalog using the provided `catalog_name` and the current schema using the provided `schema_name`. |

Note

Queries and commands that use fully qualified identifiers to interact with objects like tables, views, functions, or models do not change the current catalog or schema and always refer to the object specified.
