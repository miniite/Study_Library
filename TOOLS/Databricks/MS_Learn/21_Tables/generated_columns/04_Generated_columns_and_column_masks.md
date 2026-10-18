---
id: "TOOLS/Databricks/MS_Learn/21_Tables/generated_columns/04_Generated_columns_and_column_masks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake generated columns - Generated columns and column masks

[← Identity columns](<03_Identity_columns.md>) · [overview ↑](<_index.md>) · section 4/4 of [Delta Lake generated columns](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Delta Lake generated columns on Azure Databricks automatically compute and store column values from user-defined expressions, enabling derived partitions and reducing write complexity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns](https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A generated column cannot reference a column that has a column mask applied because the generated value would reveal the underlying data that the mask protects. This raises an error and the query fails. See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).

Here are examples of the errors:

- You cannot create a generated column whose expression references a masked column. Raises [COLUMN\_MASKS\_GENERATED\_COLUMN\_UNSUPPORTED](https://learn.microsoft.com/en-us/azure/databricks/error-messages/error-classes#column_masks_generated_column_unsupported).

  ```sql
  CREATE TABLE tbl (
    a INT MASK masking_function,
    generated_col INT GENERATED ALWAYS AS (a + 1)
  ) USING DELTA;
  ```
- You cannot apply a column mask to a column that a generated column already references. Raises [COLUMN\_MASKS\_REFERENCED\_BY\_GENERATED\_COLUMN.ADD\_MASK](https://learn.microsoft.com/en-us/azure/databricks/error-messages/column-masks-referenced-by-generated-column-error-class#add_mask).

  ```sql
  CREATE TABLE tbl (
    a INT,
    generated_col INT GENERATED ALWAYS AS (a + 1)
  ) USING DELTA;

  ALTER TABLE tbl ALTER COLUMN a SET MASK masking_function;
  ```
- Reads from a table where a generated column already references a masked column are also blocked. Raises [COLUMN\_MASKS\_REFERENCED\_BY\_GENERATED\_COLUMN.READ\_BLOCKED](https://learn.microsoft.com/en-us/azure/databricks/error-messages/column-masks-referenced-by-generated-column-error-class#read_blocked).

To resolve all of these errors, you must redesign the table so that generated columns and masked columns don't overlap.
