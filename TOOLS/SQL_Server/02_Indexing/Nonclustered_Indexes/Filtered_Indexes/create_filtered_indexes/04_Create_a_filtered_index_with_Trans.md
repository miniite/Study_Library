---
id: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/04_Create_a_filtered_index_with_Trans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create filtered indexes - Create a filtered index with Transact-SQL

[← Create a filtered index with SSMS](<03_Create_a_filtered_index_with_SSMS.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create filtered indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - A filtered index is an optimized disk-based rowstore nonclustered index especially suited to cover queries that select from a well-defined subset of data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The code samples in this article use the `AdventureWorks2025`, `AdventureWorksDW2025`, or `AdventureWorksLT2025` sample database, which you can download from the [Azure Data SQL Samples Repository](https://github.com/microsoft/sql-server-samples) GitHub repository.

1. In **Object Explorer**, connect to an instance of Database Engine.

1. On the Standard bar, select **New Query**.

1. Copy and paste the following example into the query window and select **Execute**.

```sql
USE AdventureWorks2022;
GO

DROP INDEX IF EXISTS FIBillOfMaterialsWithEndDate
    ON Production.BillOfMaterials
GO

CREATE NONCLUSTERED INDEX FIBillOfMaterialsWithEndDate
    ON Production.BillOfMaterials (ComponentID, StartDate)
    WHERE EndDate IS NOT NULL ;
GO
```

The filtered index `FIBillOfMaterialsWithEndDate` is valid for the following query. [Display an actual execution plan](<../../../../04_Query_Processing/Execution_Plans/display_an_actual_execution_plan.md>) to determine if the query optimizer used the filtered index.

```sql
USE AdventureWorks2022;
GO

SELECT ProductAssemblyID, ComponentID, StartDate
FROM Production.BillOfMaterials
WHERE EndDate IS NOT NULL
    AND ComponentID = 5
    AND StartDate > '01/01/2008' ;
GO
```

## Related content

- [CREATE INDEX (Transact-SQL)](<../../../Index_DDL_Reference/create_index_transact_sql/_index.md>)
- [Index architecture and design guide](<../../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>)
- [Display an actual execution plan](<../../../../04_Query_Processing/Execution_Plans/display_an_actual_execution_plan.md>)
- [Indexes](<../../../Index_Design_Methodology/indexes.md>)
