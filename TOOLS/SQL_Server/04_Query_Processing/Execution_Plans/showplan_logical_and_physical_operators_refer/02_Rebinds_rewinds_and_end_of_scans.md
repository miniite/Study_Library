---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/showplan_logical_and_physical_operators_refer/02_Rebinds_rewinds_and_end_of_scans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logical and physical showplan operator reference - Rebinds, rewinds, and end-of-scans

[← Operator types](<01_Operator_types.md>) · [Operator descriptions →](<03_Operator_descriptions.md>) · section 2/3 of [Logical and physical showplan operator reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about the logical and physical operators for XML and graphical showplans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference](https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following counters appear in showplan output and help you understand how often an operator runs again.

The **ActualRebinds** and **ActualRewinds** counts that appear in showplan output refer to the number of times that the `Open()` method is called. Unless an operator is on the inner side of a nested loops join, **ActualRebinds** equals one, and **ActualRewinds** equals zero. If an operator is on the inner side of a loop join, the total number of rebinds and rewinds should equal the number of rows processed on the outer side of the join. A rebind means that one or more of the correlated parameters of the join changed and the inner side must be reevaluated. A rewind means that none of the correlated parameters changed and the prior inner result set might be reused.

**ActualRebinds** and **ActualRewinds** are present in XML showplan output produced by using `SET STATISTICS XML ON` and the graphical showplan. They're populated for operators such as **Index Spool**, **Remote Query**, **Row Count Spool**, **Sort**, **Table Spool**, and **Table-valued function**. **ActualRebinds** and **ActualRewinds** might also be populated for operators such as **Assert** and **Filter** when the **StartupExpression** attribute is set to `TRUE`.

When **ActualRebinds** and **ActualRewinds** are present in an XML showplan, they're comparable to **EstimateRebinds** and **EstimateRewinds**. When they're absent, the estimated number of rows (**EstimateRows**) is comparable to the actual number of rows (**ActualRows**). Actual graphical showplan output displays zeros for the actual rebinds and actual rewinds when they're absent.

A related counter, **ActualEndOfScans**, is available in the XML and graphical showplan. Whenever a physical operator reaches the end of its data stream, this counter increments by one. A physical operator can reach the end of its data stream zero, one, or multiple times. As with rebinds and rewinds, the end of scans count can be more than one, only if the operator is on the inner side of a loop join. The end of scans count should be less than or equal to the sum of the number of rebinds and rewinds.

## How the Query Optimizer maps logical and physical operators

The Query Optimizer creates a query plan as a tree consisting of logical operators. After the Query Optimizer creates the plan, it chooses a physical operator for each logical operator. The Query Optimizer uses a [cost-based approach](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) to determine which physical operator implements a logical operator.

Usually, a logical operation can be implemented by multiple physical operators. However, in rare cases, a physical operator can implement multiple logical operations as well.

## Batch mode execution

Batch mode execution is a query processing method used to process multiple rows together (hence the term *batch*) rather than one row at a time. Batch mode processing uses algorithms that are optimized for multi-core CPUs and increased memory throughput on modern hardware. Batch mode can be used by a set of operators for both rowstore and columnstore objects. For more information, see [Query processing architecture guide](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

## How to read an execution plan

In the graphical execution plan, arrows point from right to left, representing data flow. At run time, this works in the opposite direction: operators are pull-based and only do work when asked for data.

The root operator calls `GetRow()` on its child, which calls its own children, until a leaf node reads a row from storage and returns it up the chain. A **Clustered Index Scan** under a **Top** operator, for example, doesn't scan the entire table. The scan stops as soon as **Top** has enough rows. In batch mode, each call returns a batch of rows instead of a single row. Both reading directions are useful: right to left shows what data enters each operator, while left to right shows which operator drives the work.
