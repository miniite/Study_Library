---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manually_apply/02_Apply_a_row_filter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually apply row filters and column masks - Apply a row filter

[← Requirements](<01_Requirements.md>) · [Row filter examples →](<03_Row_filter_examples.md>) · section 2/7 of [Manually apply row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Apply row filters and column masks using mapping tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a row filter, you write a function (UDF) to define the filter policy and then apply it to a table. Each table can have only one row filter. A row filter accepts zero or more input parameters where each input parameter binds to one column of the corresponding table.

Important

UDF parameter types must match the data types of the table columns passed to them. If a column type differs from the UDF parameter type, such as a `STRING` column passed to an `INT` parameter, the column value is implicitly cast. With ANSI mode disabled, values that can't be cast are silently converted to `NULL`, which can cause the filter to produce incorrect results without raising an error. For details, see [Data type mismatch behavior](<../filters_and_masks/_index.md>).

You can apply a row filter using Catalog Explorer or SQL commands. The Catalog Explorer instructions assume that you have already created a function and registered it in Unity Catalog. The SQL instructions include examples of creating a row filter function and applying it to a table.

Note

If you're using Lakeflow pipelines, you can use the Lakeflow pipelines Python API to create streaming tables or materialized views that use row filters and column masks. See [Publish tables with row filters and column masks](<../../07_Data_Engineering/unity_catalog/_index.md>).

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Browse or search for the table you want to filter.
3. On the **Overview** tab, under **Row filter**, click **Add filter**.
4. On the **Add row filter** dialog, select the catalog and schema that contain the filter function, then select the function.
5. On the expanded dialog, view the function definition and select the table columns that match the columns included in the function statement.
6. Click **Add**.

To remove the filter from the table, click **fx Row filter** and click **Remove**.

### SQL

To create a row filter, and then add it to an existing table, use `CREATE FUNCTION` and apply the function using `ALTER TABLE`. You can also apply a function when you create a table using `CREATE TABLE`.

1. Create the row filter:

   ```sql
   CREATE FUNCTION <function_name> (<parameter_name> <parameter_type>, ...)
   RETURN {filter clause whose output must be a boolean};
   ```
2. Apply the row filter to a table using a column name:

   ```sql
   ALTER TABLE <table_name> SET ROW FILTER <function_name> ON (<column_name>, ...);
   ```

**Additional syntax examples**:

- Apply the row filter to a table using a constant literal that matches a function parameter:

  ```sql
  ALTER TABLE <table_name> SET ROW FILTER <function_name> ON (<constant_literal>, ...);
  ```
- Remove a row filter from a table:

  ```sql
  ALTER TABLE <table_name> DROP ROW FILTER;
  ```
- Modify a row filter:

  ```sql
  CREATE OR REPLACE FUNCTION <function_name> (<parameter_name> <parameter_type>, ...)
  RETURN {filter clause whose output must be a boolean};
  ```
- Delete a row filter:

  ```sql
  ALTER TABLE <table_name> DROP ROW FILTER;
  DROP FUNCTION <function_name>;
  ```

  Note

  You must perform the `ALTER TABLE ... DROP ROW FILTER` command before you drop the function. If you don't, the table will be in an inaccessible state.

  If the table becomes inaccessible in this way, alter the table and drop the orphaned row filter reference using `ALTER TABLE <table_name> DROP ROW FILTER;`.

See also [`ROW FILTER` clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-row-filter).
