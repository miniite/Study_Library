---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/13_Performance_troubleshooting_and_be"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Performance, troubleshooting, and best practices

[← T-SQL building blocks for PolyBase - Useful metadata functions](<12_T_SQL_building_blocks_for_PolyBase.md>) · [overview ↑](<_index.md>) · section 13/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you implement data virtualization, use these guides to optimize performance, diagnose issues, and ensure production readiness:

| Area | Article | Details |
| --- | --- | --- |
| **PolyBase performance** | [Performance considerations in PolyBase for SQL Server](<../polybase_performance.md>) | Statistics, pushdown, parallelism, and memory management |
| **Pushdown computation** | [Pushdown computations in PolyBase](<../polybase_pushdown_computation/_index.md>) | Specifies which operations push to the remote source |
| **How to tell if pushdown occurred** | [How to tell if external pushdown occurred](<../polybase_how_to_tell_pushdown_computation/_index.md>) | Query plans and DMVs |
| **Troubleshooting** | [Monitor and troubleshoot PolyBase](<../polybase_troubleshooting/_index.md>) | Common errors and resolutions |
| **Kerberos connectivity** | [Troubleshoot PolyBase Kerberos connectivity](<../polybase_troubleshoot_connectivity/_index.md>) | |
| **FAQ** | [PolyBase frequently asked questions](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-faq.yml) | |
| **Errors and solutions** | [PolyBase errors and possible solutions](<../polybase_errors_and_possible_solutions.md>) | |

## Related content

- [PolyBase overview](<../overview/_index.md>)
- [Get started with PolyBase in SQL Server 2022](<../polybase_get_started/_index.md>)
- [PolyBase Transact-SQL reference](<../polybase_t_sql_objects.md>)
- [Type mapping with PolyBase](<../polybase_type_mapping.md>)
- [Install PolyBase on Windows](<../polybase_installation/_index.md>)
- [Install PolyBase on Linux](<../polybase_linux_setup/_index.md>)
