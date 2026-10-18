---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manually_apply/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually apply row filters and column masks - Requirements

[← overview](<_index.md>) · [Apply a row filter →](<02_Apply_a_row_filter.md>) · section 1/7 of [Manually apply row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Apply row filters and column masks using mapping tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add row filters and column masks to tables, you must have:

- A workspace that is enabled for Unity Catalog.
- A SQL UDF that is registered in Unity Catalog. To use Python or Scala logic, first create a Python or Scala UDF, then create a SQL UDF that calls it. The SQL UDF is what you apply as the row filter or column mask. For an example, see [Column mask with Python UDF](#wrapper-example).
  For best practices and limitations of UDFs, see [Row filters and column masks](<../filters_and_masks/_index.md>).

You must also meet the following requirements:

- To assign a function that adds row filters or column masks to a table, you must have the `EXECUTE` privilege on the function, `USE SCHEMA` on the schema, and `USE CATALOG` on the parent catalog.
- If you are adding filters or masks when you create a *new* table, you must have the `CREATE TABLE` privilege on the schema.
- If you are adding or removing filters or masks on an *existing* table, you must be the table owner, or have both the `MANAGE` and `SELECT` privileges on the table.
- If the same statement also changes the table schema (for example, adding a new column with a mask), you additionally need the `MODIFY` privilege on the table.

To access a table that has row filters or column masks, your compute resource must meet one of these requirements:

- A SQL warehouse.
- Standard access mode (formerly shared access mode) on Databricks Runtime 12.2 LTS or above.
- Dedicated access mode (formerly single user access mode) on Databricks Runtime 15.4 LTS or above.

You cannot read row filters or column masks using dedicated compute on Databricks Runtime 15.3 or below.

To take advantage of the data filtering provided in Databricks Runtime 15.4 LTS and above, you must also verify that your workspace is enabled for serverless compute, because the data filtering functionality that supports row filters and column masks runs on serverless compute. You might be charged for serverless compute resources when you use compute configured as dedicated access mode to read tables that use row filters or column masks. Write operations to these tables are only supported on Databricks Runtime 16.3 and above, and must use supported patterns such as `MERGE INTO`. See [Fine-grained access control on dedicated compute](<../../18_Compute/single_user_fgac/_index.md>).

Note

**Row filters and column masks are retained when replacing a table.**

If you run `REPLACE TABLE`, any existing row filter is retained regardless of schema changes. Column masks are also retained if the new table includes columns with the same names as those that had masks in the original table. In both cases, the policies are preserved even if they are not explicitly redefined. This prevents accidental loss of data access policies.

However, if a retained policy references a column that was removed or changed, subsequent queries might fail. To resolve this, update or drop the policy using `ALTER TABLE`.
