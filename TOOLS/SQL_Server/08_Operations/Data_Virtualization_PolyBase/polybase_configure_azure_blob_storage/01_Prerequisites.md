---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_azure_blob_storage/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-azure-blob-storage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in Azure Blob Storage - Prerequisites

[← overview](<_index.md>) · [Configure an external table →](<02_Configure_an_external_table.md>) · section 1/3 of [Configure PolyBase to access external data in Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - The article uses PolyBase on a SQL Server instance with Azure Blob Storage. PolyBase is suited for ad hoc queries of external tables and data import/export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-azure-blob-storage](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-azure-blob-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you haven't installed PolyBase, see [Install PolyBase on Windows](<../polybase_installation/_index.md>). The installation article explains the prerequisites.

### SQL Server 2022

In SQL Server 2022 (16.x), configure your external data sources to use new connectors when you connect to Azure Storage. The following table summarizes the change:

| External Data Source | From | To |
| --- | --- | --- |
| Azure Blob Storage | wasb[s] | abs |
| ADLS Gen 2 | abfs[s] | adls |

### Configure Azure Blob Storage connectivity

First, configure SQL Server PolyBase to use Azure Blob Storage.

1. Run [sp_configure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql) with `'hadoop connectivity'` set to an Azure Blob Storage provider. To find the value for providers, see [PolyBase connectivity configuration](<../polybase_connectivity_configuration_transact.md>). By Default, the Hadoop connectivity is set to `7`.

   ```sql
   -- Values map to various external data sources.
   -- Example: value 7 stands for Hortonworks HDP 2.1 to 2.6 on Linux,
   -- 2.1 to 2.3 on Windows Server, and Azure Blob Storage
   EXECUTE sp_configure
       @configname = 'hadoop connectivity',
       @configvalue = 7;
   GO

   RECONFIGURE;
   ```

1. Restart SQL Server using **services.msc**. Restarting SQL Server restarts these services:

   - SQL Server PolyBase Data Movement Service
   - SQL Server PolyBase Engine

   ![Screenshot of stop and start PolyBase services in services.msc.](<../../../_media/polybase_stop_start_065154.png>)

1. Restart SQL Server using **services.msc**. Restarting SQL Server restarts these services:

   - SQL Server PolyBase Data Movement Service
   - SQL Server PolyBase Engine

   ![Screenshot of stop and start PolyBase services in services.msc.](<../../../_media/polybase_stop_start_065154.png>)
