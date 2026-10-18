---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manually_apply/04_Apply_a_column_mask"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually apply row filters and column masks - Apply a column mask

[← Row filter examples](<03_Row_filter_examples.md>) · [Column mask examples →](<05_Column_mask_examples.md>) · section 4/7 of [Manually apply row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Apply row filters and column masks using mapping tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To apply a column mask, create a function (UDF) and apply it to a table column.

Important

UDF parameter types must match the data types of the columns passed to them. If a column type differs from the UDF parameter type, the column value is implicitly cast. With ANSI mode disabled, values that can't be cast are silently converted to `NULL`, which can cause the mask to produce incorrect results without raising an error. For details, see [Data type mismatch behavior](<../filters_and_masks/_index.md>).

You can apply a column mask using Catalog Explorer or SQL commands. The Catalog Explorer instructions assume that you have already created a function and registered it in Unity Catalog. The SQL instructions include examples of creating a column mask function and applying it to a table column.

Note

If you're using Lakeflow pipelines, you can use the Lakeflow pipelines Python API to create streaming tables or materialized views that use row filters and column masks. See [Publish tables with row filters and column masks](<../../07_Data_Engineering/unity_catalog/_index.md>).

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Browse or search for the table.
3. On the **Overview** tab, find the row you want to apply the column mask to and click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) **Mask** edit icon.
4. On the **Add column mask** dialog, select the catalog and schema that contain the filter function, then select the function.
5. On the expanded dialog, view the function definition. If the function includes any parameters in addition to the column being masked, select the table columns in which you want to cast those additional function parameters.
6. Click **Add**.

To remove the column mask from the table, click **fx Column mask** in the table row and click **Remove**.

### SQL

To create a column mask and add it to an existing table column, use `CREATE FUNCTION` and apply the masking function using `ALTER TABLE`. You can also apply a function when you create a table using `CREATE TABLE`.

You use `SET MASK` to apply the masking function. Within the `MASK` clause, you can use any of the Azure Databricks built-in runtime functions or call other user-defined functions. Common use cases include inspecting the identity of the invoking user running the function by using `session_user()` or getting the groups they are a member of using `is_account_group_member()`. For details, see [Column `mask` clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-column-mask) and [Built-in functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin).

1. Create a column mask:

   ```sql
   CREATE FUNCTION <function_name> (<parameter_name> <parameter_type>, ...)
   RETURN {expression with the same type as the first parameter};
   ```
2. Apply the column mask to a column in an existing table:

   ```sql
   ALTER TABLE <table_name> ALTER COLUMN <col_name> SET MASK <mask_func_name> USING COLUMNS <additional_columns>;
   ```

**Additional syntax examples**:

- Apply the column mask to a column in an existing table using a constant literal that matches a function parameter:

  ```sql
  ALTER TABLE <table_name> ALTER COLUMN <col_name> SET MASK <mask_func_name> USING COLUMNS (<constant_name>, ...);
  ```
- Remove a column mask from a column in a table:

  ```sql
  ALTER TABLE <table_name> ALTER COLUMN <column where mask is applied> DROP MASK;
  ```
- Modify a column mask:

  ```sql
  CREATE OR REPLACE FUNCTION <function_name> (<parameter_name> <parameter_type>, ...)
  RETURN {expression with the same type as the first parameter};
  ```
- Delete a column mask:

  ```sql
  ALTER TABLE <table_name> ALTER COLUMN <column where mask is applied> DROP MASK;
  DROP FUNCTION <function_name>;
  ```

  Note

  You must perform the `ALTER TABLE` command before dropping the function or the table will be in an inaccessible state.

  If the table becomes inaccessible in this way, alter the table and drop the orphaned mask reference using `ALTER TABLE <table_name> ALTER COLUMN <column where mask is applied> DROP MASK;`.
