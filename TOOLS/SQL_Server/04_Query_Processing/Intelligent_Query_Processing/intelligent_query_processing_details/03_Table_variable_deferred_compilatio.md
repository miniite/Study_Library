---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_details/03_Table_variable_deferred_compilatio"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing features in detail - Table variable deferred compilation

[← Scalar UDF inlining](<02_Scalar_UDF_inlining.md>) · [Parameter Sensitivity Plan Optimization →](<04_Parameter_Sensitivity_Plan_Optimiz.md>) · section 3/8 of [Intelligent query processing features in detail](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Intelligent query processing features described in detail.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** SQL Server (Starting with SQL Server 2019 (15.x)), Azure SQL Database

**Table variable deferred compilation** improves plan quality and overall performance for queries referencing table variables. During optimization and initial plan compilation, this feature propagates cardinality estimates that are based on actual table variable row counts. This exact row count information is then used for optimizing downstream plan operations.

With table variable deferred compilation, compilation of a statement that references a table variable is deferred until the first actual execution of the statement. This deferred compilation behavior is identical to the behavior of temporary tables. This change results in the use of actual cardinality instead of the original one-row guess.

To enable table variable deferred compilation, enable database compatibility level 150 or higher for the database you're connected to when the query runs.

Table variable deferred compilation **doesn't** change any other characteristics of table variables. For example, this feature doesn't add column statistics to table variables.

Table variable deferred compilation **doesn't increase recompilation frequency**. Rather, it shifts where the initial compilation occurs. The resulting cached plan generates based on the initial deferred compilation table variable row count. The cached plan is reused by consecutive queries. It's reused until the plan is evicted or recompiled.

A table variable row count that's used for initial plan compilation represents a typical value might be different from a fixed row count guess. If it's different, downstream operations benefit. Performance might not be improved by this feature if the table variable row count varies significantly across executions.

<a id="disabling-table-variable-deferred-compilation-without-changing-the-compatibility-level"></a>

### Disable table variable deferred compilation without changing the compatibility level

Disable table variable deferred compilation at the database or statement scope while still maintaining database compatibility level 150 and higher. To disable table variable deferred compilation for all query executions originating from the database, execute the following example within the context of the applicable database:

```sql
ALTER DATABASE SCOPED CONFIGURATION SET DEFERRED_COMPILATION_TV = OFF;
```

To re-enable table variable deferred compilation for all query executions originating from the database, execute the following example within the context of the applicable database:

```sql
ALTER DATABASE SCOPED CONFIGURATION SET DEFERRED_COMPILATION_TV = ON;
```

You can also disable table variable deferred compilation for a specific query by assigning DISABLE_DEFERRED_COMPILATION_TV as a USE HINT query hint. For example:

```sql
DECLARE @LINEITEMS TABLE (
    L_OrderKey INT NOT NULL,
    L_Quantity INT NOT NULL);

INSERT @LINEITEMS
SELECT L_OrderKey,
       L_Quantity
FROM dbo.lineitem
WHERE L_Quantity = 5;

SELECT O_OrderKey,
       O_CustKey,
       O_OrderStatus,
       L_QUANTITY
FROM ORDERS, @LINEITEMS
WHERE O_ORDERKEY = L_ORDERKEY
      AND O_OrderStatus = 'O'
OPTION (USE HINT('DISABLE_DEFERRED_COMPILATION_TV'));
```
