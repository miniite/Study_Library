---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_hadoop/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-hadoop"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in Hadoop - Prerequisites

[← overview](<_index.md>) · [Enable pushdown computation →](<02_Enable_pushdown_computation.md>) · section 1/4 of [Configure PolyBase to access external data in Hadoop](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - The article uses PolyBase on a SQL Server instance with Hadoop. PolyBase is suited for ad hoc queries of external tables and data import/export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-hadoop](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-hadoop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- If PolyBase isn't installed, see [Install PolyBase on Windows](<../polybase_installation/_index.md>). The installation article explains the prerequisites.

- Starting with SQL Server 2019 (15.x), you must also [enable the PolyBase feature](<../polybase_installation/_index.md>).

- PolyBase supports two Hadoop providers, Hortonworks Data Platform (HDP) and Cloudera Distributed Hadoop (CDH). Hadoop follows the "Major.Minor.Version" pattern for its new releases, and all versions within a supported major and minor release are supported. For information about supported versions of Hortonworks Data Platform (HDP) and Cloudera Distributed Hadoop (CDH), see [PolyBase connectivity configuration](<../polybase_connectivity_configuration_transact.md>).

> **Note**
> PolyBase supports Hadoop encryption zones starting with SQL Server 2016 SP1 CU7 and SQL Server 2017 CU3. If you're using [PolyBase scale-out groups](<../polybase_scale_out_groups.md>), all compute nodes must also be on a build that includes support for Hadoop encryption zones.

### Configure Hadoop connectivity

First, configure SQL Server PolyBase to use your specific Hadoop provider.

1. Run [sp_configure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql) with `hadoop connectivity` and set a value for your provider. To find the value for your provider, see [PolyBase connectivity configuration](<../polybase_connectivity_configuration_transact.md>).

   ```sql
   -- Values map to various external data sources.
   -- Example: value 7 stands for Hortonworks HDP 2.1 to 2.6 on Linux,
   -- 2.1 to 2.3 on Windows Server, and Azure Blob Storage
   EXECUTE sp_configure
       @configname = 'hadoop connectivity',
       @configvalue = 7;
   GO

   RECONFIGURE;
   GO
   ```

1. Restart SQL Server by using **services.msc**. Restarting SQL Server also restarts these services:

   - SQL Server PolyBase Data Movement Service
   - SQL Server PolyBase Engine

   ![Screenshot showing how to stop and start PolyBase services in services.msc.](<../../../_media/polybase_stop_start_065154.png>)

<a id="pushdown"></a>
