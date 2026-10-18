---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/views_529de1"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External access to views

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/external-access/views)

<!-- explainer:start -->
> **From Microsoft Learn** - Access Unity Catalog views from external engines using the Unity REST API or Iceberg REST catalog, with Apache Spark configuration and SQL examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/views](https://learn.microsoft.com/en-us/azure/databricks/external-access/views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

External access to views through the Iceberg REST catalog is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Accessing views through the Unity REST API is generally available.

External engines can query Unity Catalog views using the following APIs:

- [Unity REST API](<unity_rest/_index.md>) for views over Delta Lake tables.
- [Iceberg REST catalog](<iceberg/_index.md>) for views over Iceberg-compatible tables.

The external engine runs the view's SQL and reads the underlying tables. The reader must have access to the view and every referenced view or table.

## Requirements

- Enable **External data access** for the metastore. See [Enable external data access to Unity Catalog](<admin.md>).
- Grant `USE CATALOG` and `USE SCHEMA` on the parent catalogs and schemas, `SELECT` on the view and every referenced view or table, and `EXTERNAL USE SCHEMA` on the schemas containing those tables.
- Authenticate with a Azure Databricks personal access token or OAuth token.
- Use view SQL that is compatible with the external engine.

## Query views from Apache Spark

Minimum versions for the Spark examples:

- Apache Spark 4.0.
- For Delta views: Unity Catalog Spark connector 0.6.0 and Delta Lake 4.3.0.
- For Iceberg views: Apache Iceberg 1.10.0.

Use Unity Catalog catalog names as Spark catalog names, including for catalogs referenced by the view.

### Views over Delta tables

Configure Spark using [Access Databricks tables from Delta clients](<unity_rest/_index.md>), with the Spark, Unity Catalog connector, and Delta Lake versions listed above.

To query the view, replace `<catalog>`, `<schema>`, and `<view>` with your catalog, schema, and view names, then run the following SQL in Spark:

```sql
SELECT * FROM <catalog>.<schema>.<view>;
```

### Views over Iceberg tables

Configure Spark using [Access Azure Databricks tables from Apache Iceberg clients](<iceberg/_index.md>), with the Spark and Iceberg versions listed above.

To query the view, replace `<catalog>`, `<schema>`, and `<view>` with your catalog, schema, and view names, then run the following SQL in Spark:

```sql
SELECT * FROM <catalog>.<schema>.<view>;
```

## Limitations

- Creating and altering views from external compute is unsupported.
- The external engine must support view definitions in the Spark SQL dialect. Queries that reference the view use the external engine's SQL dialect.

For Iceberg REST catalog access:

- Views with fine-grained access control policies, custom resolution paths, or user-defined functions are unsupported.
- Historical view versions are unsupported.
- Spark uses the reader's SQL settings. Results or errors can differ from Databricks Runtime.
