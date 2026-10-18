---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/showplan_logical_and_physical_operators_refer/01_Operator_types"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logical and physical showplan operator reference - Operator types

[← overview](<_index.md>) · [Rebinds, rewinds, and end-of-scans →](<02_Rebinds_rewinds_and_end_of_scans.md>) · section 1/3 of [Logical and physical showplan operator reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about the logical and physical operators for XML and graphical showplans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference](https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Operators are classified as logical and physical operators.

### Logical operators

Logical operators describe the relational algebraic operation used to process a query. In other words, logical operators describe conceptually what operation needs to be performed.

### Physical operators

Physical operators implement the operation described by logical operators. Each physical operator is an object or routine that performs an operation. For example, some physical operators access columns or rows from a table, index or view. Other physical operators perform operations such as calculations, aggregations, data integrity checks or joins. Physical operators have costs associated with them.

The physical operators initialize, collect data, and close. Specifically, the physical operator can answer the following three method calls:

- `Open()`: The `Open()` method causes a physical operator to initialize itself and set up any required data structures. While the physical operator might receive many `Open()` calls, it usually receives only one.

- `GetRow()`: The `GetRow()` method causes a physical operator to get the first, or subsequent row of data. The physical operator might receive zero or many `GetRow()` calls.

- `Close()`: The `Close()` method causes a physical operator to perform some clean-up operations and shut itself down. A physical operator only receives one `Close()` call, but a `Close()` call isn't always guaranteed.

The `GetRow()` method returns one row of data, and the number of times it's called appears as **ActualRows** in the showplan output that is produced by the graphical and XML showplan. For more information about these `SET` options, see [SET STATISTICS PROFILE](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-profile-transact-sql) and [SET STATISTICS XML](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-xml-transact-sql).

### Language elements

Some operators in a query plan represent Transact-SQL *language elements* rather than relational operations. These include constructs such as variable assignment, type conversion, and control flow (`IF`/`WHILE`). Language elements aren't classified as logical or physical operators.
