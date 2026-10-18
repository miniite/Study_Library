---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manually_apply/03_Row_filter_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually apply row filters and column masks - Row filter examples

[← Apply a row filter](<02_Apply_a_row_filter.md>) · [Apply a column mask →](<04_Apply_a_column_mask.md>) · section 3/7 of [Manually apply row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Apply row filters and column masks using mapping tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example creates a SQL user-defined function that applies to members of the group `admin` in the region `US`.

When this sample function is applied to the `sales` table, members of the `admin` group can access all records in the table. If the function is called by a non-admin, the `RETURN_IF` condition fails and the `region='US'` expression is evaluated, filtering the table to only show records in the `US` region.

```sql
CREATE FUNCTION us_filter(region STRING)
RETURN IF(IS_ACCOUNT_GROUP_MEMBER('admin'), true, region='US');
```

Apply the function to a table as a row filter. Subsequent queries from the `sales` table then return a subset of rows.

```sql
CREATE TABLE sales (region STRING, id INT);
ALTER TABLE sales SET ROW FILTER us_filter ON (region);
```

Disable the row filter. Future user queries from the `sales` table then return all of the rows in the table.

```sql
ALTER TABLE sales DROP ROW FILTER;
```

Create a table with the function applied as a row filter as part of the `CREATE TABLE` statement. Future queries from the `sales` table then each return a subset of rows.

```sql
CREATE TABLE sales (region STRING, id INT)
WITH ROW FILTER us_filter ON (region);
```
