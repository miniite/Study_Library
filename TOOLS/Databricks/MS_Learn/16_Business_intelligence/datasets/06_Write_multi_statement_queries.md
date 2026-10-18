---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/datasets/06_Write_multi_statement_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage dashboard datasets - Write multi-statement queries

[← Generate views from datasets](<05_Generate_views_from_datasets.md>) · [overview ↑](<_index.md>) · section 6/6 of [Create and manage dashboard datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create and manage dashboard datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sometimes, you might want to construct a dataset using multiple SQL statements. To run multiple statements, end each statement with a semicolon (`;`). When you run those commands to create the dataset, the output shows the results of the last statement in the editor. This dataset is used for any related visualizations on the canvas.

Statements are local to the dataset in which they are issued. For example, if you create a dataset with a `USE` statement to set the catalog or schema, that setting applies only to that dataset.

### Examples

The following examples demonstrate common uses for multi-statement queries.

#### Set the catalog and schema

You can write a `USE` statement to declare the catalog and schema for the table in your query. The following query contains three statements. The first sets the catalog name. The second sets the schema. The `SELECT` statement references only the table name because the catalog and schema have been set. See [USE CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-use-catalog).

```sql
USE CATALOG samples;
USE SCHEMA tpch;
SELECT * FROM customer;
```

#### Set ANSI mode

You can set a query to run with `ANSI_MODE` set to `TRUE` or `FALSE`. For Databricks SQL, the system default value for `ANSI_MODE` is `TRUE`. See [ANSI\_MODE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/parameters/ansi_mode).

The following query sets `ANSI_MODE` to `FALSE` so that invalid data type inputs return `NULL` instead of throwing an error.

```sql
SET ANSI_MODE = FALSE;
SELECT cast('a' AS INTEGER);
```

#### Parameterize complex queries

You can use multiple statements to parameterize the view name for a common table expression or other complex query.

The following query creates two temporary views. The `SELECT` statement uses the `IDENTIFIER` clause to interpret the input string as a table name. See [IDENTIFIER clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names-identifier-clause).

```sql
CREATE TEMPORARY VIEW v1 AS SELECT 1;
CREATE TEMPORARY VIEW v2 AS SELECT 2;
SELECT * FROM IDENTIFIER(:view_name)
```

#### Set variables

The following query declares a variable and value in the first statement. The second statement changes the value of the variable. The third statement shows the end value for the variable is 5. See [SET variable](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-set-variable) for details and complete syntax for using temporary variables.

```sql
DECLARE VARIABLE myvar1 INT DEFAULT 7;
SET VAR myvar1 = 5;
VALUES (myvar1);
```
