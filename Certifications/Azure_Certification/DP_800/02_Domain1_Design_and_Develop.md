---
id: "Certifications/Azure_Certification/DP_800/02_Domain1_Design_and_Develop"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/DP_800"
tools: ["Azure", "SQL_Server"]
source: "https://youtu.be/ETr7V-oFUGE?t=546"
license: "Microsoft Reactor sessions and study guide (c) Microsoft - personal study notes, do not redistribute"
---

# Domain 1: Design and Develop Database Solutions (35-40 %)

[↑ DP-800 hub](<_index.md>) · [← Overview](<01_Exam_Overview_Format_and_Scoring.md>) · [Domain 2 →](<03_Domain2_Secure_Optimize_Deploy.md>)

<!-- explainer:start -->
> Everything in the first skill area: database objects, programmability objects, advanced T-SQL and AI-assisted authoring. Each block lists the official skill bullets, the exam-relevant points from the Reactor sessions, and links to the existing library notes that teach the topic in depth.
>
> Sources: official study guide; [Module 1 deep dive](https://youtu.be/ETr7V-oFUGE?t=546) (Reactor, 2026-05-19); [Exam Tour](https://youtu.be/jP38-a-waQA?t=624).
<!-- explainer:end -->

The tour session's framing: "design the database properly first so it can scale, perform and support the AI features added later". The sample questions are mostly *which object / which function* choices.

## 1.1 Design and implement database objects

**Official skills:** tables (data types, size, columns, indexes, columnstore); specialized tables (in-memory, temporal, external, **ledger**, **graph**); JSON columns and indexes; constraints (PK, FK, UNIQUE, CHECK, DEFAULT); SEQUENCEs; partitioning for tables and indexes.

### Platform choice
SQL Server on-prem (full control, self-managed) · Docker containers (fast dev/prod spin-up) · Azure SQL Database / Managed Instance (PaaS, built-in HA) · **SQL database in Fabric** (integrates with OneLake, Copilot, **automatic mirroring to OneLake as Delta/Parquet**).

### Table design and data types
- Pick the right type and size early; technical debt grows with the table.
- Normalise to 3NF, denormalise selectively for heavy workloads. Every table gets a primary key (it drives the default clustered index).
- `int` rather than `bigint` when range allows; `datetime2(n)` with only the precision you need; `decimal` not `float` for exact financial values.

### Table types: choose by workload

![Specialized table types](<_media/d1_specialized_table_types.jpg>)

| Table type | What it gives you | Exam hook |
|---|---|---|
| In-memory (memory-optimized) | schema-only or schema-and-data durability, all in RAM | latency-critical OLTP, staging |
| **Temporal** | system-versioned history; query "as of" a point in time | undo bad UPDATE/DELETE, replaces trigger-based audit |
| **External** | PolyBase-style virtual access to Blob/S3/other sources, no data movement | query data lake files from SQL |
| **Ledger** | tamper-evident, cryptographically verifiable (updatable or append-only) | audit/financial integrity |
| **Graph** | node and edge tables queried with `MATCH` | "model complex relationships and traverse efficiently" (sample question) |

### Indexes

![Optimize with indexes](<_media/d1_optimize_with_indexes.jpg>)
- **Clustered**: one per table, defines physical order. **Nonclustered**: up to 999 per table, fast lookups. Know the difference for the exam.
- **Columnstore**: analytics workloads. **Filtered**: index a subset of rows. **Full-text**: long text.
- **JSON index** and **vector index** are new in SQL Server 2025 / Azure SQL.
- Index columns used in `WHERE`, `JOIN`, `ORDER BY`; push wide columns into `INCLUDE` rather than the key.

### Constraints

![Constraints and JSON support](<_media/d1_constraints_and_json.jpg>)
PK: unique, not null, clustered by default. FK: referential actions (CASCADE, NO ACTION...). UNIQUE: allows **one** NULL, creates a nonclustered index. CHECK: e.g. salary > 0. DEFAULT: value when none supplied.

### JSON, SEQUENCE, partitioning
- Native `json` type (up to 2 GB per value per the session); a **JSON index** covers paths without computed columns.
- **SEQUENCE**: an independent number generator (control next value, cycle, reserve ranges for data moved between environments, share across tables).
![SEQUENCE vs IDENTITY and partitioning strategy](<_media/d1_sequences_and_partitioning.jpg>)

- **SEQUENCE vs IDENTITY** (slide): sequence is database-level and shareable across tables, can pre-generate with `NEXT VALUE FOR`, supports `CYCLE`, works across linked servers; identity is column-level, one table, only on INSERT, no cycling, and has `SET IDENTITY_INSERT` issues.
- **Partitioning**: partition *function* (boundaries) + partition *scheme* (filegroups). **Align indexes** with the table's scheme. Benefits: partition **switching** (near-instant archive/purge), per-partition index rebuild, sliding window; worthwhile mainly for very large tables.

**Library notes:** [Primary and unique keys](<../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Primary_and_Unique_Keys.md>) · [Foreign keys](<../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Foreign_Keys.md>) · [CHECK and NOT NULL](<../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Check_and_NOT_NULL_Constraints.md>) · [Composite indexes](<../../../01_Databases_and_SQL/Query_Performance/Indexing/Composite_Indexes_and_Column_Order.md>) · [JSON and text-search indexes](<../../../01_Databases_and_SQL/Query_Performance/Indexing/JSON_and_Text_Search_Indexes.md>) · [SQL Server indexing](<../../../TOOLS/SQL_Server/02_Indexing/_index.md>) · [Columnstore](<../../../TOOLS/SQL_Server/02_Indexing/Columnstore/_index.md>) · [Special indexes (JSON, vector, full-text)](<../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/_index.md>) · [In-Memory OLTP](<../../../TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/_index.md>) · [Temporal and graph tables](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/Temporal_and_Graph_Tables/_index.md>) · [PolyBase / external tables](<../../../TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/_index.md>) · [Partitioning strategy](<../../../01_Databases_and_SQL/Database_Operations/Partitioning/Partition_Pruning/Partitioning_Strategy.md>) · [Migrating to partitioned tables](<../../../01_Databases_and_SQL/Database_Operations/Migrations/Concurrent_Index_Builds/Migrating_to_Partitioned_Tables.md>)

## 1.2 Implement programmability objects

**Official skills:** create views, scalar functions, table-valued functions, stored procedures, triggers.

![Views](<_media/d1_views.jpg>)

![Stored procedures](<_media/d1_stored_procedures.jpg>)

![User-defined functions](<_media/d1_user_defined_functions.jpg>)

Function slide recap: **scalar** (one value; row-by-row execution can hurt large sets; `SCHEMABINDING` + deterministic enables indexed computed columns); **inline TVF** (single SELECT, inlined by the optimiser like a parameterised view, best performance, preferred); **multi-statement TVF** (fills a `@table` variable, not inlined, often estimated at 1 or 100 rows; use only when logic cannot be one query; interleaved execution since 2017/2019 helps cardinality).

| Object | Remember | Library note |
|---|---|---|
| **View** | virtual table: hides join complexity, exposes chosen columns, grant SELECT without base-table access; `WITH CHECK OPTION`; **indexed view** (materialised, needs `SCHEMABINDING` + unique clustered index, auto-maintained on DML = write overhead); partitioned views are rare. Best practice: schemabinding, no `SELECT *`, avoid nesting beyond two levels. | [Using views effectively](<../../../01_Databases_and_SQL/Database_Objects/Views/Using_Views_Effectively.md>), [Materialized view trade-offs](<../../../01_Databases_and_SQL/Database_Objects/Views/Materialized_View_Trade-offs.md>) |
| **Stored procedure** | input/output parameters, return value, temp tables, `TRY...CATCH` with transactions, `EXECUTE AS`, `SET NOCOUNT ON`; dynamic SQL is powerful but hard to debug and a **security risk**. **Parameter sniffing**: cached plan for the first parameter set suits later ones badly; mitigations `OPTION (RECOMPILE)`, `OPTIMIZE FOR`; newer versions reduce this. | [Fundamentals](<../../../01_Databases_and_SQL/Database_Objects/Stored_Procedures/Stored_Procedure_Fundamentals.md>), [Parameters](<../../../01_Databases_and_SQL/Database_Objects/Stored_Procedures/Procedure_Parameters.md>), [Performance and design](<../../../01_Databases_and_SQL/Database_Objects/Stored_Procedures/Stored_Procedure_Performance_and_Design.md>), [Parameter sensitivity](<../../../TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/_index.md>) |
| **Scalar function** | returns exactly one value; usable in SELECT, WHERE, even CHECK constraints | [Programmable objects](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/Programmable_Objects/_index.md>) |
| **Table-valued function** | returns a table; **inline** (single statement, optimiser-friendly) vs **multi-statement** | [CROSS/OUTER APPLY](<../../../TOOLS/SQL_Server/T-SQL/CROSS_APPLY_and_OUTER_APPLY.md>) |
| **Trigger** | **DML** (INSERT/UPDATE/DELETE on a table), **DDL** (schema events), **logon**. Keep logic minimal, no nesting, never rely on firing order, test multi-row operations. Temporal tables replace many audit triggers. | [DML vs DDL triggers](<../../../01_Databases_and_SQL/Database_Objects/Triggers/DML_vs_DDL_Triggers.md>), [Behaviour and alternatives](<../../../01_Databases_and_SQL/Database_Objects/Triggers/Triggers_Behavior_Performance_and_Alternatives.md>) |

Paging remark from the session ("use OFFSET instead of TOP"): OFFSET/FETCH is the standard paging syntax, but deep pages get slower; see [OFFSET pitfalls](<../../../01_Databases_and_SQL/Query_Performance/Indexing/Offset_Pagination_Pitfalls.md>) and [keyset pagination](<../../../01_Databases_and_SQL/Query_Performance/Indexing/Keyset_Pagination.md>).

## 1.3 Write advanced T-SQL code

**Official skills:** CTEs; window functions; **JSON functions** (`JSON_OBJECT`, `JSON_ARRAY`, `JSON_ARRAYAGG`, `JSON_CONTAINS`, `OPENJSON`, `JSON_VALUE`); **regular expressions** (`REGEXP_LIKE`, `REGEXP_REPLACE`, `REGEXP_SUBSTR`, `REGEXP_INSTR`, `REGEXP_COUNT`, `REGEXP_MATCHES`, `REGEXP_SPLIT_TO_TABLE`); **fuzzy matching** (`EDIT_DISTANCE`, `EDIT_DISTANCE_SIMILARITY`, `JARO_WINKLER_DISTANCE`); graph `MATCH`; correlated queries; error handling.

- **CTEs**: readable stepwise queries, also with INSERT/UPDATE/DELETE; recursive CTEs have a max-recursion limit; stack them carefully and test each layer.
- **Window functions**: `OVER (PARTITION BY ... ORDER BY ... ROWS BETWEEN ...)`, ranking, running totals, `LAG`/`LEAD`; a named `WINDOW` clause lets you define a window once and reuse the alias (SQL Server 2022 and later).
- **JSON**: `FOR JSON PATH/AUTO` to shape output (joins become nested), `OPENJSON` to shred, `JSON_VALUE` scalar, `JSON_QUERY` object/array, `JSON_MODIFY`, `JSON_OBJECT`/`JSON_ARRAY` to construct, `ISJSON` to validate (returns 1/0/NULL). Two of the six sample questions in the tour were JSON.
- **Regex and fuzzy matching** are new in SQL Server 2025 / Azure SQL: use them to filter, clean and de-duplicate; fuzzy functions give a distance/similarity you threshold on.
- **Graph**: node/edge tables + `MATCH` for social networks, fraud rings.
- **Error handling**: `TRY...CATCH`, `THROW`, `XACT_ABORT`, custom errors (`THROW` needs no msdb registration).

**Library notes:** [CTEs in SQL Server](<../../../TOOLS/SQL_Server/SQL_Server_Platform/CTEs_in_SQL_Server.md>) · [Recursive CTEs](<../../../01_Databases_and_SQL/SQL_Language/CTEs_and_Recursive_Queries/Recursive_CTEs_and_Materialization.md>) · [Table expressions](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/Table_Expressions/_index.md>) · [Window function fundamentals](<../../../01_Databases_and_SQL/SQL_Language/Window_Functions/Window_Function_Fundamentals_and_Performance.md>) · [LAG and LEAD](<../../../01_Databases_and_SQL/SQL_Language/Window_Functions/LAG_and_LEAD.md>) · [SQL Server window functions](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/Window_Functions/_index.md>) · [JSON and XML](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/_index.md>) · [MERGE pitfalls and error handling](<../../../TOOLS/SQL_Server/T-SQL/MERGE_Pitfalls_and_Error_Handling.md>) · [Commit, rollback, savepoints](<../../../01_Databases_and_SQL/Transactions_and_Concurrency/ACID_Transactions/Commit_Rollback_and_Savepoints.md>)

## 1.4 Design and implement SQL solutions with AI-assisted tools

**Official skills:** interpret the **security impact** of AI-assisted tools; enable **GitHub Copilot** and **Microsoft Copilot in Fabric**; configure model and **MCP** tool options in a chat session; create **GitHub Copilot instruction files**; connect to **MCP server endpoints** (Microsoft SQL Server, Fabric lakehouse).

- Copilot in SSMS 22 (and VS Code) generates and explains T-SQL; needs **an active internet connection** to reach the AI model, **not** a dedicated SQL instance.
- **Instruction files** give Copilot repository-specific context (naming, conventions).
- **MCP (Model Context Protocol)** lets the assistant talk to SQL Server / Fabric lakehouse endpoints, which is also where security questions arise (least privilege, what the tool may read or change).
- **Content filtering** is the GitHub Copilot feature that protects against harmful code generation (sample question).

**Library notes:** [AI coding assistants](<../../../TOOLS/AI_Coding_Assistants/_index.md>)

## Self-check

1. Which table type for "traverse many-to-many relationships efficiently"? *(Graph.)*
2. Which index feature requires `SCHEMABINDING`? *(Indexed view.)*
3. How many NULLs does a UNIQUE constraint allow? *(One in SQL Server.)*
4. Which function builds a JSON object from key-value pairs? Which validates a string? *(`JSON_OBJECT`; `ISJSON`.)*
5. Fix for parameter sniffing without changing indexes? *(`OPTION (RECOMPILE)` / `OPTIMIZE FOR`.)*
