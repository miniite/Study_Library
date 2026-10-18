---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks/05_Data_type_mismatch_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks - Data type mismatch behavior

[← Performance recommendations](<04_Performance_recommendations.md>) · [Limitations →](<06_Limitations.md>) · section 5/6 of [Row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a row filter or column mask, the data type of each table column passed to the function must match the corresponding parameter type in the UDF. If there is a type mismatch, such as a `STRING` column passed to an `INT` parameter, Databricks implicitly casts the column value to the parameter type, which can cause unexpected behavior when the column contains values that can't be converted.

With ANSI mode disabled (`spark.sql.ansi.enabled = false`), uncastable values are silently converted to `NULL`, no error is raised, and the UDF receives `NULL` instead of the actual column value. This can produce incorrect results, such as a row filter that returns all rows instead of filtering them, or a column mask that masks the wrong values. Databricks recommends enabling ANSI mode (`spark.sql.ansi.enabled = true`), which raises an error when a cast fails, making the problem immediately visible, instead of silently returning `NULL`.

### Example: Row filter with a type mismatch

Consider a table with a `STRING` column and a row filter whose parameter is accidentally declared as `INT` instead of `STRING`:

```sql
SET spark.sql.ansi.enabled = false;

CREATE TABLE employees (
  id INT,
  salary INT,
  department STRING
);

INSERT INTO employees VALUES
  (91, 200000, null),
  (1, 200000, 'exec'),
  (2, 50000, 'engineering'),
  (3, 150000, 'exec');

-- Bug: parameter type is INT, but the column is STRING
CREATE FUNCTION salary_filter(dept INT) RETURNS BOOLEAN
RETURN dept IS NULL;

ALTER TABLE employees SET ROW FILTER salary_filter ON (department);
```

When queried, the `department` values `'exec'` and `'engineering'` can't be cast to `INT`, so they are silently converted to `NULL`. Because the filter returns `true` when the input is `NULL`, all rows are returned instead of only the rows where `department` is actually `NULL`:

```sql
SELECT * FROM employees;
```

| ID | salary | department |
| --- | --- | --- |
| 91 | 200000 | null |
| 1 | 200000 | exec |
| 2 | 50000 | engineering |
| 3 | 150000 | exec |

The correct UDF definition uses `STRING` as the parameter type to match the column:

```sql
CREATE FUNCTION salary_filter(dept STRING) RETURNS BOOLEAN
RETURN dept IS NULL;
```

With this fix, the query returns only the row where `department` is `NULL`.
