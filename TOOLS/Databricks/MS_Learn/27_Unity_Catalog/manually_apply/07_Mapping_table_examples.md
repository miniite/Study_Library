---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manually_apply/07_Mapping_table_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually apply row filters and column masks - Mapping table examples

[← Use mapping tables to create an access-control list](<06_Use_mapping_tables_to_create_an_ac.md>) · [overview ↑](<_index.md>) · section 7/7 of [Manually apply row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Apply row filters and column masks using mapping tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use a mapping table to check if the current user is in a list:

```sql
USE CATALOG main;
```

Create a new mapping table:

```sql
DROP TABLE IF EXISTS valid_users;

CREATE TABLE valid_users(username string);
INSERT INTO valid_users
VALUES
  ('fred@databricks.com'),
  ('barney@databricks.com');
```

Create a new filter:

Note

All filters run with definer's rights except for functions that check user context (for example, the `SESSION_USER` and `IS_ACCOUNT_GROUP_MEMBER` functions) which run as the invoker.

In this example, the function checks whether the current user is in the `valid_users` table. If the user is found, the function returns true.

```sql
DROP FUNCTION IF EXISTS row_filter;

CREATE FUNCTION row_filter()
  RETURN EXISTS(
    SELECT 1 FROM valid_users v
    WHERE v.username = SESSION_USER()
);
```

The example below applies the row filter during table creation. You can also add the filter later using an `ALTER TABLE` statement. When applying the filter to unspecified columns, use the `ON ()` syntax. For a specific column, use `ON (column);`. For more details, see [Parameters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-row-filter#parameters).

```sql
DROP TABLE IF EXISTS data_table;

CREATE TABLE data_table
  (x INT, y INT, z INT)
  WITH ROW FILTER row_filter ON ();

INSERT INTO data_table VALUES
  (1, 2, 3),
  (4, 5, 6),
  (7, 8, 9);
```

Select data from the table. This should only return data if the user is in the `valid_users` table.

```sql
SELECT * FROM data_table;
```

Create a mapping table comprising accounts that should always have access to view all the rows in the table, regardless of the column values:

```sql
CREATE TABLE valid_accounts(account string);
INSERT INTO valid_accounts
VALUES
  ('admin'),
  ('cstaff');
```

Now, create a SQL UDF that returns `true` if the values of all columns in the row are less than five or if the invoking user is a member of the above mapping table.

```sql
CREATE FUNCTION row_filter_small_values (x INT, y INT, z INT)
  RETURN (x < 5 AND y < 5 AND z < 5)
  OR EXISTS(
    SELECT 1 FROM valid_accounts v
    WHERE IS_ACCOUNT_GROUP_MEMBER(v.account));
```

Finally, apply the SQL UDF to the table as a row filter:

```sql
ALTER TABLE data_table SET ROW FILTER row_filter_small_values ON (x, y, z);
```
