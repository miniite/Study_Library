---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hive_metastore/04_Views_in_Hive_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in the legacy Hive metastore - Views in Hive metastore

[← Managed tables in Hive metastore](<03_Managed_tables_in_Hive_metastore.md>) · [Legacy Hive tables and HiveQL support →](<05_Legacy_Hive_tables_and_HiveQL_supp.md>) · section 4/5 of [Database objects in the legacy Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about differences between Unity Catalog database objects and database objects in the legacy Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can declare a view in Hive metastore backed by any data source supported by Azure Databricks. In Unity Catalog, you can only declare views against Unity Catalog tables and views, including foreign tables, materialized views, and OpenSharing tables.

Because of the ability to declare views against non-tabular data sources, views in Hive metastore can grant unexpected or unintended access to data in combination with other access configurations in the user environment.

For example, consider the following:

- A table `my_table` is defined using the DBFS mount path `/mnt/my_table`.
  - DBFS mount credentials are stored in the workspace, so all users have access to this path by default.
- Table ACLs are used to restrict access to `my_table` to a group of users.
  - Legacy table ACLs only apply on compute configured with standard access mode or SQL warehouses.
- A view `my_view` is defined directly against the cloud URI backing the same data files `'abfss://container-name@storage-account-name.dfs.core.windows.net/my_table'`.
  - URI credentials rely on access policies defined in the Spark session or compute configuration.

The view `my_view` has the following properties:

- It does not use the DBFS mount credentials used to mount cloud object storage to `/mnt/my_table`.
- It does not respect the table ACLs set on `my_table`, regardless of compute configurations.
- It requires a data access policy configured for compute that provides read access to `'abfss://container-name@storage-account-name.dfs.core.windows.net/my_table'`.

Note

This is one example of unexpected behavior you might encounter, and not comprehensive of all the potential pitfalls presented by views in legacy Hive metastore. Databricks recommends using Unity Catalog for all view definitions.
