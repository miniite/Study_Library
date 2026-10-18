---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/03_Use_an_existing_Delta_table_in_Uni"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Use an existing Delta table in Unity Catalog as a feature table

[← Create a feature table in Unity Catalog](<02_Create_a_feature_table_in_Unity_Ca.md>) · [Use a streaming table or materialized view created by Lakeflow pipelines as a feature table →](<04_Use_a_streaming_table_or_materiali.md>) · section 3/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Any Delta table in Unity Catalog with a primary key can be a feature table in Unity Catalog, and you can use the Features UI and API with the table.

Note

- Only the table owner can declare primary key constraints. The owner's name is displayed on the table detail page of Catalog Explorer.
- Verify the data type in the Delta table is supported by Feature Engineering in Unity Catalog. See [Supported data types](<../feature_store/03_Supported_data_types.md#supported-data-types>).
- The [`TIMESERIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint) keyword requires Databricks Runtime 13.3 LTS or above.

If an existing Delta table does not have a [primary key constraint](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-add-constraint), you can create one as follows:

1. Set primary key columns to `NOT NULL`. For each primary key column, run:

   ```sql
   ALTER TABLE <full_table_name> ALTER COLUMN <pk_col_name> SET NOT NULL
   ```
2. Alter the table to add the primary key constraint:

   ```sql
   ALTER TABLE <full_table_name> ADD CONSTRAINT <pk_name> PRIMARY KEY(pk_col1, pk_col2, ...)
   ```

   `pk_name` is the name of the primary key constraint. By convention, you can use the table name (without schema and catalog) with a `_pk` suffix. For example, a table with the name `"ml.recommender_system.customer_features"` would have `customer_features_pk` as the name of its primary key constraint.

   To make the table a [time series feature table](<../time_series/_index.md>), specify the [`TIMESERIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint) keyword on one of the primary key columns, as follows:

   ```sql
   ALTER TABLE <full_table_name> ADD CONSTRAINT <pk_name> PRIMARY KEY(pk_col1 TIMESERIES, pk_col2, ...)
   ```

   After you add the primary key constraint on the table, the table appears in the Features UI and you can use it as a feature table.
