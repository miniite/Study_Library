---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_pushdown_computation/02_Key_beneficial_scenarios_of_pushdo"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pushdown computations in PolyBase - Key beneficial scenarios of pushdown computation

[← Enable pushdown computation](<01_Enable_pushdown_computation.md>) · [Syntax that prevents pushdown →](<03_Syntax_that_prevents_pushdown.md>) · section 2/4 of [Pushdown computations in PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Enable pushdown computation to improve performance of queries on your Hadoop cluster. You can select a subset of rows/columns in an external table for pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With PolyBase pushdown computation, you can delegate computation tasks to external data sources. This reduces the workload on the SQL Server instance and can significantly improve performance.

SQL Server can push joins, projections, aggregations, and filters to external data sources, taking advantage of remote compute and restricting the data sent over the network.

### Join pushdown

PolyBase can facilitate pushdown of the join operator when you join two external tables on the same external data source, which greatly improves performance.

When the external data source performs the join, it reduces the amount of data movement and improves query performance. Without join pushdown, SQL Server must bring the data from both tables locally into `tempdb` and then perform the join.

In the case of *distributed joins* (joining a local table to an external table), unless your filter applies to the joined external table, SQL Server must bring all data from the external table locally into `tempdb` to perform the join operation. For example, the following query has no filtering on the external table join condition, which results in reading all data from the external table.

```sql
SELECT * FROM LocalTable L
JOIN ExternalTable E on L.id = E.id
```

Since the join uses the `E.id` column of the external table, when you add a filter condition to that column, SQL Server can push down the filter, reducing the number of rows read from the external table.

```sql
SELECT * FROM LocalTable L
JOIN ExternalTable E on L.id = E.id
WHERE E.id = 20000
```

### Select a subset of rows

Use predicate pushdown to improve performance for a query that selects a subset of rows from an external table.

In this example, SQL Server initiates a map-reduce job to retrieve the rows that match the predicate `customer.account_balance < 200000` on Hadoop. Because the query can complete successfully without scanning all of the rows in the table, only the rows that meet the predicate criteria are copied to SQL Server. This saves significant time and requires less temporary storage space when the number of customer balances < 200000 is small in comparison with the number of customers with account balances >= 200000.

```sql
SELECT * FROM customer WHERE customer.account_balance < 200000;
SELECT * FROM SensorData WHERE Speed > 65;
```

### Select a subset of columns

Use predicate pushdown to improve performance for a query that selects a subset of columns from an external table.

In this query, SQL Server initiates a map-reduce job to preprocess the Hadoop delimited-text file so that only the data for the two columns, customer.name and customer.zip_code, will be copied to SQL Server.

```sql
SELECT customer.name, customer.zip_code
FROM customer
WHERE customer.account_balance < 200000;
```

### Pushdown for basic expressions and operators

SQL Server allows these basic expressions and operators for predicate pushdown:

- Binary comparison operators (`<`, `>`, `=`, `!=`, `<>`, `>=`, `<=`) for numeric, date, and time values.
- Arithmetic operators (`+`, `-`, `*`, `/`, `%`).
- Logical operators (`AND`, `OR`).
- Unary operators (`NOT`, `IS NULL`, `IS NOT NULL`).

The operators `BETWEEN`, `NOT`, `IN`, and `LIKE` can be pushed down depending on how the query optimizer rewrites the operator expressions as a series of statements using basic relational operators.

The query in this example has multiple predicates that can be pushed down to Hadoop. SQL Server can push map-reduce jobs to Hadoop to perform the predicate `customer.account_balance <= 200000`. The expression `BETWEEN 92656 AND 92677` is also composed of binary and logical operations that can be pushed to Hadoop. The logical **AND** in `customer.account_balance AND customer.zipcode` is a final expression.

Given this combination of predicates, the map-reduce jobs can perform all of the WHERE clause. Only the data that meets the `SELECT` criteria is copied back to SQL Server.

```sql
SELECT * FROM customer
WHERE customer.account_balance <= 200000
AND customer.zipcode BETWEEN 92656 AND 92677;
```

### Supported functions for pushdown

SQL Server allows these functions for predicate pushdown:

String functions:
- `CONCAT`
- `DATALENGTH`
- `LEN`
- `LIKE`
- `LOWER`
- `LTRIM`
- `RTRIM`
- `SUBSTRING`
- `UPPER`

Mathematical functions:
- `ABS`
- `ACOS`
- `ASIN`
- `ATAN`
- `CEILING`
- `COS`
- `EXP`
- `FLOOR`
- `POWER`
- `SIGN`
- `SIN`
- `SQRT`
- `TAN`

General functions:
- `COALESCE` \*
- `NULLIF`

\* Using with `COLLATE` can prevent pushdown in some scenarios. For more information, see [Collation conflict](#collation-conflict).

Date & time functions:
- `DATEADD`
- `DATEDIFF`
- `DATEPART`
