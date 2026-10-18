---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/performance_recommendations/05_Join_pushdown_in_Lakehouse_Federat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation performance recommendations - Join pushdown in Lakehouse Federation

[← Enable parallel reads for JDBC connectors](<04_Enable_parallel_reads_for_JDBC_con.md>) · [overview ↑](<_index.md>) · section 5/5 of [Lakehouse Federation performance recommendations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to improve the performance of Databricks Lakehouse Federation queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types#runtime-releases).

Learn how join pushdown works in Databricks Lakehouse Federation.

### Join pushdown overview

Join pushdown is a query optimization technique where Databricks pushes join operations to the remote database engine instead of fetching data and performing the join locally. This significantly reduces network traffic and improves query performance by leveraging the remote database's built-in join capabilities.

### Supported data sources

The following data sources support join pushdown:

- Oracle
- PostgreSQL
- MySQL
- SQL Server
- Teradata
- Redshift
- Snowflake
- BigQuery

This feature is Generally Available and enabled by default for Redshift, Snowflake, and BigQuery. The following limitations and requirements only apply to the Oracle, PostgreSQL, MySQL, SQL Server, and Teradata connectors.

### Requirements

- You must use compute on Databricks Runtime 17.2 or above.
- SQL warehouses must be Pro or Serverless and must use 2025.30.
- On the **Previews** page of the Databricks UI, you must toggle **Join Pushdown for Federated Queries (Public Preview)** on.

### Limitations

- Only inner, left-outer, and right-outer joins are supported.
- Aliases in a join's children are only supported in Databricks Runtime 17.3 and above.

### Node hierarchy requirements

For a join to be pushed down, all nodes in the left and right child branches must also be pushable. The following rules apply:

- **Supported child nodes**: Only joins, filters, sample, and scan nodes can appear below a join in the query plan for pushdown to succeed.
- **Unsupported child nodes**: If limit, offset, or aggregate operations appear in either the left or right branch below a join, the join cannot be pushed down.
- **Operations on top of joins**: Aggregate, limit, and offset operations can be pushed down when applied on top of a join.

### Identify supported and unsupported join patterns

```sql
-- Supported: Join two table scans
SELECT *
FROM table1
INNER JOIN table2
ON col_from_table1 = col_from_table2 + 1

-- Supported: Join two table scans with a nested select query
SELECT *
FROM (SELECT a FROM table1) q1
INNER JOIN (SELECT a FROM table2) q2
ON q1.a = q2.a + 1

-- Supported: Child subqueries with aliases in projection (:re[DBR] 17.3+)
SELECT *
FROM (SELECT a AS a1 FROM table1) t1
INNER JOIN (SELECT a AS a2 FROM table2) t2
ON t1.a1 = t2.a2 + 1

-- Supported: Join with filters below
SELECT *
FROM (SELECT * FROM table1 WHERE a > 10) t1
INNER JOIN (SELECT * FROM table2 WHERE b < 20) t2
ON t1.id = t2.id

-- Supported: Aggregate on top of join
SELECT COUNT(*)
FROM table1 t1
INNER JOIN table2 t2
ON t1.id = t2.id

-- Not supported: Join on top of aggregate
SELECT *
FROM (SELECT id, COUNT(*) as cnt FROM table1 GROUP BY id) t1
INNER JOIN table2 t2
ON t1.id = t2.id

-- Not supported: Join on top of limit
SELECT *
FROM (SELECT * FROM table1 LIMIT 100) t1
INNER JOIN table2 t2
ON t1.id = t2.id
```

### Observability

Use `EXPLAIN FORMATTED` to verify that your join is being pushed down:

```sql
EXPLAIN FORMATTED
SELECT *
FROM foreign_catalog.schema.table1 t1
INNER JOIN foreign_catalog.schema.table2 t2
ON t1.id = t2.id
```

Example output showing successful join pushdown:

```
== Physical Plan ==
*(1) Scan JDBCRelation
PushedFilters: [id = id_1],
PushedJoins:
   [L]: Relation: foreign_catalog.schema.table1
        PushedFilters: [ID IS NOT NULL]
   [R]: Relation: foreign_catalog.schema.table2
        PushedFilters: [ID IS NOT NULL]
```

In this output:

- `id_1` is an alias that Databricks automatically generates to resolve ambiguity when columns have duplicate names.
- The `PushedFilters` above `PushedJoins` represent the actual join conditions being pushed to the remote database.
- The `PushedFilters` in each relation ([L] and [R]) show additional filter predicates applied to each table.
