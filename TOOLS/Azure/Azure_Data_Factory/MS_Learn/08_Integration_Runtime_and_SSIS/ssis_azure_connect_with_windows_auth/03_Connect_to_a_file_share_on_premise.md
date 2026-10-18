---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/ssis_azure_connect_with_windows_auth/03_Connect_to_a_file_share_on_premise"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data stores and file shares with Windows authentication from SSIS packages in Azure - Connect to a file share on premises

[← Connect to a SQL Server on premises](<02_Connect_to_a_SQL_Server_on_premise.md>) · [overview ↑](<_index.md>) · section 3/3 of [Access data stores and file shares with Windows authentication from SSIS packages in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to configure SSIS catalog in Azure SQL Database and Azure-SSIS Integration Runtime in Azure Data Factory to run packages that access data stores and file shares with Windows authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth](https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To check whether you can connect to a file share on premises, do the following things:

1. To run this test, find a non-domain-joined computer.

2. On the non-domain-joined computer, run the following commands. These commands open a command prompt window with the domain credentials that you want to use and then test connectivity to the file share on premises by getting a directory listing.

   ```cmd
   runas.exe /netonly /user:<domain>\<username> cmd.exe
   dir \\fileshare
   ```

3. Check whether the directory listing is returned for the file share on premises.

### Prerequisites

To access a file share on premises from packages running in Azure, do the following things:

1. Allow access through Windows firewall.

2. Join your Azure-SSIS IR to a Microsoft Azure Virtual Network that is connected to the file share on premises.  For more info, see [Join Azure-SSIS IR to a Microsoft Azure Virtual Network](<../join_azure_ssis_integration_runtime_virtual_n/_index.md>).

3. Use SSISDB `catalog.set_execution_credential` stored procedure to provide credentials as described in this article.

## Connect to a file share on Azure VM

To access a file share on Azure VM from packages running in Azure, do the following things:

1. With SSMS or another tool, connect to SQL Database/SQL Managed Instance that hosts SSISDB. For more info, see [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database).

2. With SSISDB as the current database, open a query window.

3. Run the following stored procedure and provide the appropriate domain credentials:

   ```sql
   catalog.set_execution_credential @domain = N'.', @user = N'username of local account on Azure virtual machine', @password = N'password'
   ```

## Connect to a file share in Azure Files

For more info about Azure Files, see [Azure Files](https://azure.microsoft.com/services/storage/files/).

To access a file share in Azure Files from packages running in Azure, do the following things:

1. With SSMS or another tool, connect to SQL Database/SQL Managed Instance that hosts SSISDB. For more info, see [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database).

2. With SSISDB as the current database, open a query window.

3. Run the following stored procedure and provide the appropriate domain credentials:

   ```sql
   catalog.set_execution_credential @domain = N'Azure', @user = N'<storage-account-name>', @password = N'<storage-account-key>'
   ```

## Related content

- Deploy your packages. For more info, see [Deploy an SSIS project to Azure with SSMS](https://learn.microsoft.com/en-us/sql/integration-services/ssis-quickstart-deploy-ssms).
- Run your packages. For more info, see [Run SSIS packages in Azure with SSMS](https://learn.microsoft.com/en-us/sql/integration-services/ssis-quickstart-run-ssms).
- Schedule your packages. For more info, see [Schedule SSIS packages in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages-ssms).
