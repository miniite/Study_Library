---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/04_Query_external_data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Query external data

[← Which features are available where?](<03_Which_features_are_available_where.md>) · [Choose your scenario →](<05_Choose_your_scenario.md>) · section 4/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you choose a specific scenario, understand the three ways to query external data:

| Approach | Syntax | Use when | Authentication | PolyBase installation required |
| --- | --- | --- | --- | :---: |
| **OLE DB ad hoc queries** | `OPENROWSET(provider, connection, query)` | You want a quick one-time query without persistent objects, or need Microsoft Entra ID authentication | SQL authentication, Windows authentication, Microsoft Entra ID (MSOLEDBSQL) | No |
| **Ad hoc queries on files** | `OPENROWSET(BULK ...)` | You want to explore file data quickly or test schemas before creating a table | SAS token, access key, Managed Identity, Microsoft Entra ID | SQL Server 2022: Yes <sup>1</sup> <br /><br />SQL Server 2025 and later versions: No<br /><br />Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric: Built in |
| **Persistent data connectors** | `CREATE EXTERNAL TABLE` with `sqlserver://`, `oracle://`, `teradata://`, etc. | You need recurring access, governance, statistics, and pushdown computation for production | SQL authentication only | Yes |

<sup>1</sup> For cloud file access in SQL Server 2022 (16.x), you must install the PolyBase feature, but the Azure Blob Storage, ADLS Gen2, and S3-compatible storage connectors don't depend on PolyBase services. SQL Server 2025 (17.x) and later versions have native support for CSV, Parquet, and Delta without installing or running PolyBase services.

- OLE DB ad hoc queries use `OPENROWSET(provider, connection, query)` for quick one-time access to a remote data source without creating persistent objects. They can use SQL authentication, Windows authentication, or Microsoft Entra ID with MSOLEDBSQL. This scenario doesn't require PolyBase installation.
- Ad hoc queries on files use `OPENROWSET(BULK ...)` to explore file data quickly or test a schema before creating a table. They can use SAS tokens, access keys, Managed Identity, or Microsoft Entra ID. SQL Server 2022 requires the PolyBase feature installation for cloud files, but it doesn't require PolyBase services. SQL Server 2025 and later versions don't require PolyBase for cloud files. File ad hoc queries are built in to Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.
- Persistent data connectors use `CREATE EXTERNAL TABLE` with `sqlserver://`, `oracle://`, `teradata://`, and similar locations for recurring access, governance, statistics, and pushdown computation in production workloads. They require SQL authentication and PolyBase services.

### Decision guide

| Scenario | Recommendation |
| --- | --- |
| You need Microsoft Entra ID authentication for remote SQL, or want to avoid PolyBase services. | Use `OPENROWSET(MSOLEDBSQL, ...)` (ad hoc, no persistent objects). |
| You need persistent tables, statistics, or pushdown computation to remote databases. | Use `CREATE EXTERNAL TABLE` with PolyBase connectors (`sqlserver://`, `oracle://`, `teradata://`, `mongodb://`, `odbc://`). `OPENROWSET` doesn't support connectors. |
| You're exploring a new file or testing a schema. | Use `OPENROWSET(BULK ...)` (fast iteration, no persistent objects). |
| You're ingesting file data into a table with transformations. | Use `INSERT ... SELECT` from `OPENROWSET(BULK ...)`. |
| You need governance or shared access for many users or applications. | Use `CREATE EXTERNAL TABLE` so permissions and metadata are centralized. |
| You're working in SQL database in Fabric. | Use `OPENROWSET(BULK ...)` for ad hoc OneLake queries or external tables for reusable access; for external storage use OneLake shortcuts. |

- If you need Microsoft Entra ID authentication for remote SQL or want to avoid PolyBase services, use `OPENROWSET(MSOLEDBSQL, ...)` for ad hoc remote queries without persistent objects.
- If you need persistent tables, statistics, or pushdown computation to remote databases, use `CREATE EXTERNAL TABLE` with PolyBase connectors such as `sqlserver://`, `oracle://`, `teradata://`, `mongodb://`, and `odbc://`. `OPENROWSET` doesn't support these connectors.
- If you're exploring a new file or testing a schema, use `OPENROWSET(BULK ...)` for fast iteration and no persistent objects.
- If you're ingesting file data into a table with transformations, use `INSERT ... SELECT` from `OPENROWSET(BULK ...)`.
- If you need governance or shared access for many users or applications, use `CREATE EXTERNAL TABLE` so permissions and metadata are centralized.
- If you're working in SQL database in Fabric, use `OPENROWSET(BULK ...)` for ad hoc OneLake queries or external tables for reusable access, and use OneLake shortcuts for external storage.
