---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/03_Which_features_are_available_where"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Which features are available where?

[← Common use cases](<02_Common_use_cases.md>) · [Query external data →](<04_Query_external_data.md>) · section 3/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows which core PolyBase and data virtualization features are available on each SQL platform starting with SQL Server 2019. For feature availability in SQL Server 2016 and SQL Server 2017 on Windows, see [PolyBase features and limitations](<../polybase_versioned_feature_summary.md>). Use this table to determine what you can do on your platform before you use the detailed guides.

| Feature | SQL Server 2019 | SQL Server 2022 | SQL Server 2025 | Azure SQL Database | Azure SQL Managed Instance | SQL database in Microsoft Fabric |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **External tables** | Yes | Yes | Yes | Yes | Yes | Yes |
| **OPENROWSET (BULK)** | Yes <sup>1</sup> | Yes | Yes | Yes | Yes | Yes |
| **CETAS** (export) | No | Yes | Yes | No | Yes | No |
| **CSV / delimited files** | Yes <sup>2</sup> | Yes | Yes | Yes | Yes | Yes |
| **Parquet files** | No | Yes | Yes | Yes | Yes | Yes |
| **Delta Lake tables** | No | Yes | Yes | No | No | No |
| **Connect to another SQL Server** | Yes | Yes | Yes | No | No | No |
| **Connect to Azure SQL Database or Azure SQL Managed Instance** | Yes <sup>3</sup> | Yes <sup>3</sup> | Yes <sup>3</sup> | No | No | No |
| **Connect to Oracle / Teradata / MongoDB** | Yes | Yes | Yes | No | No | No |
| **Connect to Azure Blob Storage** | Yes | Yes | Yes | Yes | Yes | No |
| **Connect to ADLS Gen2** | Yes <sup>5</sup> | Yes | Yes | Yes | Yes | No |
| **Connect to S3-compatible storage** | No | Yes | Yes | No | No | No |
| **Connect to OneLake (Fabric)** | No | No | No | No | No | Yes |
| **Pushdown computation** | Yes | Yes | Yes | No | No | No |
| **Managed Identity authentication** | No | No | Yes <sup>4</sup> | Yes | Yes | No |

<sup>1</sup> SQL Server 2019 (15.x) supports `OPENROWSET(BULK...)` for local and network file paths. In SQL Server 2022 (16.x) and later versions, `OPENROWSET(BULK...)` also supports reading from cloud storage with `FORMAT = 'PARQUET'`, `FORMAT = DELTA`, and `FORMAT = 'CSV'`.

<sup>2</sup> CSV support in SQL Server 2019 (15.x) required Hadoop. In SQL Server 2022 (16.x) and later versions, CSV is natively supported without Hadoop.

<sup>3</sup> Uses the SQL Server connector (`sqlserver://`). The database-scoped credential targets the SQL endpoint. Use the same steps as for connecting to another SQL Server instance.

<sup>4</sup> Managed Identity authentication is supported for connecting to Azure Blob Storage (ABS) and ADLS Gen2. It requires Azure Arc-enabled SQL Server or SQL Server on an Azure VM for on-premises SQL Server. It's natively available on Azure SQL Database and Azure SQL Managed Instance.

<sup>5</sup> SQL Server 2019 CU11 and later versions support Azure Data Lake Storage Gen2 with the `abfs` or `abfss` prefix. In SQL Server 2022 and later versions, use the `adls` prefix.

- External tables are supported in SQL Server 2019, SQL Server 2022, SQL Server 2025, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric.
- `OPENROWSET (BULK)` is supported in SQL Server 2019, SQL Server 2022, SQL Server 2025, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. SQL Server 2019 supports local and network file paths, while SQL Server 2022 and later versions also support reading cloud storage with `FORMAT = 'PARQUET'`, `FORMAT = DELTA`, and `FORMAT = 'CSV'`.
- CETAS export isn't supported in SQL Server 2019, Azure SQL Database, or SQL database in Microsoft Fabric. CETAS export is supported in SQL Server 2022, SQL Server 2025, and Azure SQL Managed Instance.
- CSV and delimited files are supported in SQL Server 2019, SQL Server 2022, SQL Server 2025, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. SQL Server 2019 requires Hadoop for CSV support, while SQL Server 2022 and later versions support CSV natively without Hadoop.
- Parquet files aren't supported in SQL Server 2019. Parquet files are supported in SQL Server 2022, SQL Server 2025, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric.
- Delta Lake tables aren't supported in SQL Server 2019, Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric. Delta Lake tables are supported in SQL Server 2022 and SQL Server 2025.
- Connecting to another SQL Server instance is supported in SQL Server 2019, SQL Server 2022, and SQL Server 2025. Connecting to another SQL Server instance isn't supported from Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric.
- Connecting to Azure SQL Database or Azure SQL Managed Instance is supported from SQL Server 2019, SQL Server 2022, and SQL Server 2025 by using the SQL Server connector. The database-scoped credential targets the Azure SQL Database or Azure SQL Managed Instance endpoint, and the configuration steps are the same as for connecting to another SQL Server instance. These connections aren't supported from Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric.
- Connecting to Oracle, Teradata, or MongoDB is supported from SQL Server 2019, SQL Server 2022, and SQL Server 2025. These connections aren't supported from Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric.
- Connecting to Azure Blob Storage is supported from SQL Server 2019, SQL Server 2022, SQL Server 2025, Azure SQL Database, and Azure SQL Managed Instance. Connecting to Azure Blob Storage isn't supported from SQL database in Microsoft Fabric.
- Connecting to ADLS Gen2 isn't supported in SQL Server 2019 releases before CU11 or from SQL database in Microsoft Fabric. Connecting to ADLS Gen2 is supported starting with SQL Server 2019 CU11, and in SQL Server 2022, SQL Server 2025, Azure SQL Database, and Azure SQL Managed Instance.
- Connecting to S3-compatible storage isn't supported from SQL Server 2019, Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric. Connecting to S3-compatible storage is supported from SQL Server 2022 and SQL Server 2025.
- Connecting to OneLake is supported from SQL database in Microsoft Fabric. Connecting to OneLake isn't supported from SQL Server 2019, SQL Server 2022, SQL Server 2025, Azure SQL Database, or Azure SQL Managed Instance.
- Pushdown computation is supported in SQL Server 2019, SQL Server 2022, and SQL Server 2025. Pushdown computation isn't supported in Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric.
- Managed Identity authentication isn't supported in SQL Server 2019 or SQL Server 2022. Managed Identity authentication is supported in SQL Server 2025 for connections to Azure Blob Storage and ADLS Gen2, and it requires Azure Arc-enabled SQL Server or SQL Server on an Azure virtual machine. Managed Identity authentication is also supported in Azure SQL Database and Azure SQL Managed Instance, but it isn't supported in SQL database in Microsoft Fabric.

> **Note**
> Starting in SQL Server 2025 (17.x), querying data files (CSV, Parquet, and Delta) on Azure Blob Storage, ADLS Gen2, or S3-compatible storage is a native engine capability and no longer requires installing or running PolyBase services. RDBMS connectors (SQL Server, Oracle, Teradata, MongoDB, ODBC) still require PolyBase services to be installed and running. SQL Server 2025 (17.x) also adds Linux support for these connectors, which were previously available on Windows only.
