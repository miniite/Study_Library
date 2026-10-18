---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/ssis_azure_connect_with_windows_auth/01_You_can_only_use_one_set_of_creden"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data stores and file shares with Windows authentication from SSIS packages in Azure - You can only use one set of credentials + Provide domain credentials for Windows authentication

[← overview](<_index.md>) · [Connect to a SQL Server on premises →](<02_Connect_to_a_SQL_Server_on_premise.md>) · section 1/3 of [Access data stores and file shares with Windows authentication from SSIS packages in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to configure SSIS catalog in Azure SQL Database and Azure-SSIS Integration Runtime in Azure Data Factory to run packages that access data stores and file shares with Windows authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth](https://learn.microsoft.com/en-us/azure/data-factory/ssis-azure-connect-with-windows-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## You can only use one set of credentials

When you use Windows authentication in an SSIS package, you can only use one set of credentials. The domain credentials that you provide when you follow the steps in this article apply to all package executions - interactive or scheduled - on your Azure-SSIS IR until you change or remove them. If your package has to connect to multiple data stores with different sets of credentials, you should consider the above alternative methods.

To provide domain credentials that let packages use Windows authentication to access data stores on premises, do the following things:

1. With SQL Server Management Studio (SSMS) or another tool, connect to SQL Database/SQL Managed Instance that hosts SSISDB. For more info, see [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database).

2. With SSISDB as the current database, open a query window.

3. Run the following stored procedure and provide the appropriate domain credentials:

   ```sql
   catalog.set_execution_credential @user='<your user name>', @domain='<your domain name>', @password='<your password>'
   ```

4. Run your SSIS packages. The packages use the credentials that you provided to access data stores on premises with Windows authentication.

### View domain credentials

To view the active domain credentials, do the following things:

1. With SSMS or another tool, connect to SQL Database/SQL Managed Instance that hosts SSISDB. For more info, see [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database).

2. With SSISDB as the current database, open a query window.

3. Run the following stored procedure and check the output:

   ```sql
   SELECT * 
   FROM catalog.master_properties
   WHERE property_name = 'EXECUTION_DOMAIN' OR property_name = 'EXECUTION_USER'
   ```

### Clear domain credentials
To clear and remove the credentials that you provided as described in this article, do the following things:

1. With SSMS or another tool, connect to SQL Database/SQL Managed Instance that hosts SSISDB. For more info, see [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database).

2. With SSISDB as the current database, open a query window.

3. Run the following stored procedure:

   ```sql
   catalog.set_execution_credential @user='', @domain='', @password=''
   ```
