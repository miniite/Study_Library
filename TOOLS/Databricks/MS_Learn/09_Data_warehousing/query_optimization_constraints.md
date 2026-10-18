---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_optimization_constraints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-optimization-constraints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query optimization using primary key and unique constraints

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-optimization-constraints)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains how Azure Databricks can automatically optimize some queries using primary key and unique constraints with the RELY option.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-optimization-constraints](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-optimization-constraints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Primary key and unique constraints, which capture uniqueness relationships between fields in tables, can help users and tools understand relationships in your data. This article contains examples that show how you can use primary keys or unique constraints with the `RELY` option to optimize some common types of queries.

Note

Query optimizations associated with the `RELY` command require queries to run on Photon-enabled compute. See [What is Photon?](<../18_Compute/photon.md>). Photon runs by default on SQL warehouses and serverless compute for notebooks and workflows. To learn more about Photon, see [What is Photon?](<../18_Compute/photon.md>).

## Add primary key or unique constraints

You can add a primary key or unique constraint in your table creation statement, as in the following example, or add one to a table using the `ADD CONSTRAINT` clause.

```sql
CREATE TABLE customer (
  c_customer_sk int,
  PRIMARY KEY (c_customer_sk)
  )
```

In this example, `c_customer_sk` is the customer ID key. The primary key constraint specifies that each customer ID value should be unique in the table. Unique constraints follow the same pattern using `UNIQUE` instead of `PRIMARY KEY`.

Azure Databricks does not enforce key constraints. They can be validated through your existing data pipeline or ETL. See [Manage data quality with pipeline expectations](<../07_Data_Engineering/expectations/_index.md>) to learn about working expectations on streaming tables and materialized views. See [Constraints on Azure Databricks](<../21_Tables/constraints.md>) to learn about working with constraints on Delta tables.

Note

It is the user's responsibility to check whether a constraint is satisfied. Relying on a constraint that is not satisfied can lead to incorrect query results.

## Use `RELY` to enable optimizations

When you know that a primary key or unique constraint is valid, you can enable optimizations based on the constraint by specifying it with the `RELY` option. See [ADD CONSTRAINT clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-add-constraint) for the complete syntax.

The `RELY` option allows Azure Databricks to exploit the constraint to rewrite queries. The following optimizations can only be performed if the `RELY` option is specified in an `ADD CONSTRAINT` clause or `ALTER TABLE` statement.

Using `ALTER TABLE`, you can modify a table's primary key to include the `RELY` option, as shown in the following example.

```sql
ALTER TABLE
  customer DROP PRIMARY KEY;
ALTER TABLE
  customer
ADD
  PRIMARY KEY (c_customer_sk) RELY;
```

## Optimization examples

The following examples extend the previous example that creates a `customer` table where `c_customer_sk` is a verified unique identifier named as a `PRIMARY KEY` with the `RELY` option specified. The same optimizations can apply to a `UNIQUE` constraint with the `RELY` option.

### Example 1: Eliminate unnecessary aggregations

The following shows a query that applies a `DISTINCT` operation to a primary key.

```sql
SELECT
  DISTINCT c_customer_sk
FROM
  customer;
```

Because the `c_customer_sk` column is a verified `PRIMARY KEY` constraint, all values in the column are unique. With the `RELY` option is specified, Azure Databricks can optimize the query by not performing the `DISTINCT` operation.

The optimizer can also remove `DISTINCT` when the selected column is covered by a valid `UNIQUE` constraint specified with `RELY`.

### Example 2: Eliminate unnecessary joins

The following example shows a query where Azure Databricks can eliminate an unnecessary join.

The query joins a fact table, `store_sales` with a dimension table, `customer`. It performs a left outer join, so the query result includes all records from the `store_sales` table and matched records from the `customer` table. If there is no matching record in the `customer` table, the query result shows a `NULL` value for the `c_customer_sk` column.

```sql
SELECT
  SUM(ss_quantity)
FROM
  store_sales ss
  LEFT JOIN customer c ON ss.customer_sk = c.c_customer_sk;
```

To understand why this join is unnecessary, consider the query statement. It requires only the `ss_quantity` column from the `store_sales` table. The `customer` table is joined on its primary key or on a unique constraint, so each row of `store_sales` matches at most one row in `customer`. Because the operation is an outer join, all records from the `store_sales` table are preserved, so the join does not change any data from that table. The `SUM` aggregation is the same whether or not these tables are joined.

Using the primary key or unique constraint with `RELY` gives the query optimizer the information it needs to eliminate the join. The optimized query looks more like this:

```sql
SELECT
  SUM(ss_quantity)
FROM
  store_sales ss
```

## Next steps

See [View the Entity Relationship Diagram](<../06_Data_guides/entity_relationship_diagram.md>) to learn how to explore primary key and foreign key relationships in the Catalog Explorer UI.
