---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/redshift/03_Create_a_foreign_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Amazon Redshift - Create a foreign catalog

[← Create a connection](<02_Create_a_connection.md>) · [Data type mappings →](<04_Data_type_mappings.md>) · section 3/4 of [Run federated queries on Amazon Redshift](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Amazon Redshift data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift](https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

If you use the UI to create a connection to the data source, foreign catalog creation is included and you can skip this step.

A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog. To create a foreign catalog, you use a connection to the data source that has already been defined.

To create a foreign catalog, you can use Catalog Explorer or the `CREATE FOREIGN CATALOG` SQL command in an Azure Databricks notebook or the SQL query editor. You can also use the Databricks REST API or the Databricks CLI to create a catalog. See [POST /api/2.1/unity-catalog/catalogs](https://docs.databricks.com/api/workspace/catalogs/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** `CREATE CATALOG` permission on the metastore and either ownership of the connection or the `CREATE FOREIGN CATALOG` privilege on the connection.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Add a catalog** from the menu.

   Alternatively, from the **Quick access** page, click the **Catalogs** button, and then click the **Create catalog** button.
3. Follow the instructions for creating foreign catalogs in [Create catalogs](<../create_catalog/_index.md>).

### SQL

Run the following SQL command in a notebook or SQL query editor. Items in square brackets are optional. Replace the placeholder values:

- `<catalog-name>`: Name for the catalog in Azure Databricks.
- `<connection-name>`: The [connection object](<../database_federation/_index.md>) that specifies the data source, path, and access credentials.
- `<database-name>`: Name of the database you want to mirror as a catalog in Azure Databricks.

```sql
CREATE FOREIGN CATALOG [IF NOT EXISTS] <catalog-name> USING CONNECTION <connection-name>
OPTIONS (database '<database-name>');
```

## Supported pushdowns

The following pushdowns are supported:

- Filters
- Projections
- Limit
- Joins
- Aggregates (Average, Count, Max, Min, StddevPop, StddevSamp, Sum, VariancePop, VarianceSamp)
- Arithmetic operators (such as `+`, `-`, `*`, `/`)
- Comparison and logical operators
- Contains, Startswith, Endswith, Like
- Functions (ASCII, Cast, Coalesce, Concat, Lower, LPad, Reverse, RPad, Substring with positive literal positions, Translate, Trim, Upper, and other miscellaneous functions such as Alias, SortOrder)
- Sorting

The following pushdowns are not supported:

- Window functions
- Offset
