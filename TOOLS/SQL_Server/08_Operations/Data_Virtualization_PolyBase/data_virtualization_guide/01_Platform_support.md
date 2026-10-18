---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/01_Platform_support"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Platform support

[← overview](<_index.md>) · [Common use cases →](<02_Common_use_cases.md>) · section 1/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- PolyBase is a [Microsoft SQL Database Engine](https://learn.microsoft.com/en-us/sql/database-engine/sql-database-engine) feature that implements data virtualization.
- PolyBase is supported in SQL Server 2016 and later versions on Windows and in [SQL Server 2019 and later versions on Linux](<../polybase_linux_setup/_index.md>).
    - PolyBase isn't supported in SQL Server 2017 on Linux.
- PolyBase isn't supported in Azure SQL Database, but Azure SQL Database provides related data virtualization capabilities through `OPENROWSET` and external tables. For more information, see [Data virtualization with Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview).
- PolyBase isn't a feature in Azure SQL Managed Instance by name, but Azure SQL Managed Instance has data virtualization features that operate similarly. For more information, see [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview?view=azuresql-mi&preserve-view=true).
- PolyBase isn't supported in SQL database in Fabric, but SQL database in Fabric provides its own data virtualization capabilities for data in OneLake. For more information, see [Data virtualization in SQL database in Fabric](https://learn.microsoft.com/en-us/fabric/database/sql/data-virtualization).
- PolyBase isn't a feature in Fabric Data Warehouse. For data virtualization in Fabric Data Warehouse, consider [Fabric OneLake Shortcuts](https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts). For data loading articles in Fabric Data Warehouse, see [Data ingestion with T-SQL](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-tsql) and [Dimensional modeling: Load tables](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-load-tables).
