---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/24_Execution_plan_caching_and_reuse_P"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Prepare SQL statements

[← Execution plan caching and reuse - Forced parameterization](<23_Execution_plan_caching_and_reuse_F.md>) · [Execution plan caching and reuse - Parameter sensitivity →](<25_Execution_plan_caching_and_reuse_P.md>) · section 24/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine supports preparing T-SQL statements before execution. If an application needs to execute a T-SQL statement multiple times, it can use the database API to:

- Prepare the statement once. This step compiles the T-SQL statement into an execution plan.
- Execute the precompiled execution plan every time it needs to execute the statement. This approach prevents recompiling the T-SQL statement on each execution after the first time.
  Preparing and executing statements is controlled by API functions and methods. The SQL Server Native Client OLE DB Provider and the SQL Server Native Client ODBC driver support the prepare/execute model of executing T-SQL statements. On a prepare request, either the provider or the driver sends the statement to SQL Server with a request to prepare the statement. The Database Engine compiles an execution plan and returns a handle for that plan to the provider or driver. On an execute request, either the provider or the driver sends the server a request to execute the plan that is associated with the handle.

Prepared statements can't create temporary objects in the Database Engine. Prepared statements can't reference system stored procedures that create temporary objects, such as temporary tables. These procedures must be executed directly.

Excessive use of the prepare/execute model can degrade performance. If a statement is executed only once, direct execution requires only one network round-trip to the server. Preparing and executing a T-SQL statement executed only one time requires an extra network round-trip: one trip to prepare the statement and one trip to execute it.

Preparing a statement is more effective if you use parameter markers. For example, assume that an application is occasionally asked to retrieve product information from the `AdventureWorksLT2025` sample database. There are two ways the application can do this task.

By using the first approach, the application can execute a separate query for each product requested:

```sql
SELECT *
FROM Production.Product
WHERE ProductID = 63;
```

Using the second approach, the application performs the following operations:

1. Prepares a statement that contains a parameter marker (`?`).

   ```sql
   SELECT * FROM Production.Product
   WHERE ProductID = ?;
   ```

1. Binds a program variable to the parameter marker.

1. Each time product information is needed, fills the bound variable with the key value and executes the statement.

The second approach is more efficient the statement is executed more than three times.

In the Database Engine, the prepare/execute model has no significant performance advantage over direct execution, because of the way the Database Engine reuses execution plans. The Database Engine has efficient algorithms for matching current T-SQL statements with execution plans that are generated for prior executions of the same T-SQL statement. If an application executes a T-SQL statement with parameter markers multiple times, the Database Engine reuses the execution plan from the first execution for the second and subsequent executions (unless the plan ages from the plan cache). The prepare/execute model still has these benefits:

- Finding an execution plan by an identifying handle is more efficient than the algorithms used to match a T-SQL statement to existing execution plans.
- The application can control when the execution plan is created and when it's reused.
- The prepare/execute model is portable to other databases, including earlier versions of SQL Server.
