---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/10_SQL_statement_processing_Use_hints"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - Use hints with views

[← SQL statement processing - View resolution](<09_SQL_statement_processing_View_reso.md>) · [SQL statement processing - Resolve indexes on views →](<11_SQL_statement_processing_Resolve_i.md>) · section 10/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you place hints on views in a query, they might conflict with other hints that are discovered when the view expands to access its base tables. When this conflict occurs, the query returns an error. For example, consider the following view that contains a table hint in its definition:

```sql
USE AdventureWorks2025;
GO

CREATE VIEW Person.AddrState
WITH SCHEMABINDING AS
    SELECT a.AddressID,
           a.AddressLine1,
           s.StateProvinceCode,
           s.CountryRegionCode
    FROM Person.Address AS a WITH (NOLOCK), Person.StateProvince AS s
    WHERE a.StateProvinceID = s.StateProvinceID;
```

Now suppose you enter this query:

```sql
SELECT AddressID,
       AddressLine1,
       StateProvinceCode,
       CountryRegionCode
FROM Person.AddrState WITH (SERIALIZABLE)
WHERE StateProvinceCode = 'WA';
```

The query fails, because the `SERIALIZABLE` hint on the `Person.AddrState` view propagates to both the `Person.Address` and `Person.StateProvince` tables in the view when it's expanded. However, expanding the view also reveals the `NOLOCK` hint on `Person.Address`. Because the `SERIALIZABLE` and `NOLOCK` hints conflict, the resulting query is incorrect.

The `PAGLOCK`, `NOLOCK`, `ROWLOCK`, `TABLOCK`, and `TABLOCKX` table hints conflict with each other, as do the `HOLDLOCK`, `NOLOCK`, `READCOMMITTED`, `REPEATABLEREAD`, and `SERIALIZABLE` table hints.

Hints can propagate through levels of nested views. For example, suppose a query applies the `HOLDLOCK` hint on a view `v1`. When `v1` is expanded, you find that view `v2` is part of its definition. `v2`'s definition includes a `NOLOCK` hint on one of its base tables. But this table also inherits the `HOLDLOCK` hint from the query on view `v1`. Because the `NOLOCK` and `HOLDLOCK` hints conflict, the query fails.

When you use the `FORCE ORDER` hint in a query that contains a view, the position of the view in the ordered construct determines the join order of the tables within the view. For example, the following query selects from three tables and a view:

```sql
SELECT * FROM Table1, Table2, View1, Table3
WHERE Table1.Col1 = Table2.Col1
    AND Table2.Col1 = View1.Col1
    AND View1.Col2 = Table3.Col2;
OPTION (FORCE ORDER);
```

And `View1` is defined as shown in the following example:

```sql
CREATE VIEW View1 AS
    SELECT Colx,
           Coly
    FROM TableA, TableB
    WHERE TableA.ColZ = TableB.Colz;
```

The join order in the query plan is `Table1`, `Table2`, `TableA`, `TableB`, `Table3`.
