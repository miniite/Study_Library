---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/04_SQL_statement_processing_Optimize"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - Optimize SELECT statements

[← SQL statement processing - Logical operator precedence](<03_SQL_statement_processing_Logical_o.md>) · [SQL statement processing - Process a SELECT statement →](<05_SQL_statement_processing_Process_a.md>) · section 4/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A `SELECT` statement is non-procedural; it doesn't state the exact steps that the database server should use to retrieve the requested data. This declarative behavior means that the database server must analyze the statement and the database to determine the most efficient way to extract the requested data. This process is referred to as *query plan optimization*. The component that performs this task is the Query Optimizer. The input to the Query Optimizer consists of the query, the database schema (object definitions), and the object statistics. The output of the Query Optimizer is a *query execution plan*, sometimes referred to as a *query plan* or *execution plan*. The contents of an execution plan are described in more detail in [Execution plan caching and reuse](#execution-plan-caching-and-reuse).

The following diagram illustrates the inputs and outputs of the Query Optimizer during optimization of a single `SELECT` statement:

![Diagram of the query processor I/O.](<../../../_media/query_processor_io_624442.png>)

A `SELECT` statement defines only:

- The format of the result set. This is specified mostly in the select list. However, other clauses such as `ORDER BY` and `GROUP BY` also affect the final form of the result set.
- The tables that contain the source data. This is specified in the `FROM` clause.
- How the tables are logically related for the purposes of the `SELECT` statement. This is defined in the join expression, which might appear in the `WHERE` clause or in an `ON` clause following `FROM`.
- The conditions that the rows in the source tables must satisfy to qualify for the `SELECT` statement. These are specified in the `WHERE` and `HAVING` clauses.

A query execution plan defines:

- **The sequence in which the source tables are accessed.**

  Typically, the database server can access the base tables in many sequences to build the result set. For example, if the `SELECT` statement references three tables, the database server could first access `TableA`, use the data from `TableA` to extract matching rows from `TableB`, and then use the data from `TableB` to extract data from `TableC`. The other sequences in which the database server could access the tables are:

  `TableC`, `TableB`, `TableA`, or  
  `TableB`, `TableA`, `TableC`, or  
  `TableB`, `TableC`, `TableA`, or  
  `TableC`, `TableA`, `TableB`

- **The methods used to extract data from each table.**

  Generally, there are different methods for accessing the data in each table. If only a few rows with specific key values are required, the database server can quickly look up rows or scan a small index range. If all the rows in the table are required, the database server can instead scan the entire table or index. If all the rows in a table are required but there's an index whose key columns are in an `ORDER BY`, performing an index scan instead of a table scan might save a separate sort of the result set. If a table is very small, full scans might be the most efficient method for almost all access to the table.

- **The methods used to compute calculations, and how to filter, aggregate, and sort data from each table.**

  As data is accessed from tables, different methods perform calculations over data such as computing scalar values, and aggregate and sort data as defined in the query text. For example, when using a `GROUP BY` or `ORDER BY` clause, and how to filter data, for example when using a `WHERE` or `HAVING` clause.

The process of selecting one execution plan from potentially many possible plans is referred to as optimization. The Query Optimizer is one of the most important components of the Database Engine. While the Query Optimizer uses some overhead to analyze the query and select a plan, this overhead is typically saved several-fold when the Query Optimizer picks an efficient execution plan. For example, two construction companies can be given identical blueprints for a house. If one company spends a few days at the beginning to plan how to build the house, and the other company begins building without planning, the company that takes the time to plan their project probably finishes first.

The Query Optimizer is a cost-based optimizer. Each possible execution plan has an associated cost in terms of the amount of computing resources used. The Query Optimizer must analyze the possible plans and choose the one with the lowest estimated cost. Some complex statements have thousands of possible execution plans. In these cases, the Query Optimizer doesn't analyze all possible combinations. Instead, it uses complex algorithms to find an execution plan that has a cost reasonably close to the minimum possible cost.

The Query Optimizer doesn't necessarily choose the execution plan with the lowest estimated cost. It finds a plan with a reasonable estimated cost within the time available for optimization. A parallel execution plan might use more resources than a serial plan while reducing the estimated elapsed time.

The SQL Server Query Optimizer relies on statistics when it estimates the resource costs of different methods for extracting information from a table or index. Statistics are kept for columns and indexes, and hold information on the density<sup>1</sup> of the underlying data. This information indicates the selectivity of the values in a particular index or column. For example, in a table representing cars, many cars have the same manufacturer, but each car has a unique vehicle identification number (VIN). An index on the VIN is more selective than an index on the manufacturer, because VIN has lower density than manufacturer. If the index statistics aren't current, the Query Optimizer might not make the best choice for the current state of the table. For more information about densities, see [Statistics](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>).

<sup>1</sup> Density defines the distribution of unique values that exist in the data, or the average number of duplicate values for a given column. As density decreases, selectivity of a value increases.

The Query Optimizer is important because it enables the database server to dynamically adjust to changing conditions in the database without requiring input from a developer or database administrator. This feature enables developers to focus on describing the final result of the query. They can trust the Query Optimizer to build an efficient execution plan for the state of the database every time the query plan for a statement is optimized.

> **Note**
> SQL Server Management Studio has three options to display execution plans:
>
> - The **[Estimated Execution Plan](<../../Execution_Plans/display_the_estimated_execution_plan.md>)**, which is the compiled plan, as produced by the Query Optimizer.
> - The **[Actual Execution Plan](<../../Execution_Plans/display_an_actual_execution_plan.md>)**, which is the same as the compiled plan plus its execution context. This context includes runtime information available after the execution completes, such as execution warnings, or in newer versions of the Database Engine, the elapsed and CPU time used during execution.
> - The **[Live Query Statistics](<../../Execution_Plans/live_query_statistics.md>)**, which is the same as the compiled plan plus its execution context. This context includes runtime information during execution progress, and is updated every second. Runtime information includes, for example, the actual number of rows flowing through the operators.
