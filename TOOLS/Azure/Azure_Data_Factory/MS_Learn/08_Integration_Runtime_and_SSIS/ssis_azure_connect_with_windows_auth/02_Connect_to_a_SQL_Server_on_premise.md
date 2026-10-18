---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/ssis_azure_connect_with_windows_auth/02_Connect_to_a_SQL_Server_on_premise"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data stores and file shares with Windows authentication from SSIS packages in Azure - Connect to a SQL Server on premises

[← You can only use one set of credentials + Provide domain credentials for Windows authentication](<01_You_can_only_use_one_set_of_creden.md>) · [Connect to a file share on premises →](<03_Connect_to_a_file_share_on_premise.md>) · section 2/3 of [Access data stores and file shares with Windows authentication from SSIS packages in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure SSIS catalog in Azure SQL Database and Azure-SSIS Integration Runtime in Azure Data Factory to run packages that access data stores and file shares with Windows authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth](https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To check whether you can connect to a SQL Server on premises, do the following things:

1. To run this test, find a non-domain-joined computer.

2. On the non-domain-joined computer, run the following command to start SSMS with the domain credentials that you want to use:

   ```cmd
   runas.exe /netonly /user:<domain>\<username> SSMS.exe
   ```

3. From SSMS, check whether you can connect to the SQL Server on premises.

### Prerequisites

To access a SQL Server on premises from packages running in Azure, do the following things:

1.  In SQL Server Configuration Manager, enable TCP/IP protocol.

2. Allow access through Windows firewall. For more info, see [Configure Windows firewall to access SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/install/configure-the-windows-firewall-to-allow-sql-server-access).

3. Join your Azure-SSIS IR to a Microsoft Azure Virtual Network that is connected to the SQL Server on premises.  For more info, see [Join Azure-SSIS IR to a Microsoft Azure Virtual Network](<../join_azure_ssis_integration_runtime_virtual_n/_index.md>).

4. Use SSISDB `catalog.set_execution_credential` stored procedure to provide credentials as described in this article.
