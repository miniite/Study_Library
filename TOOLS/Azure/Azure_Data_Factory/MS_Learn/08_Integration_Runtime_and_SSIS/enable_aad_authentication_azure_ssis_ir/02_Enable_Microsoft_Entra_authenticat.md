---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/enable_aad_authentication_azure_ssis_ir/02_Enable_Microsoft_Entra_authenticat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Microsoft Entra authentication for Azure-SSIS integration runtime - Enable Microsoft Entra authentication on Azure SQL Managed Instance

[← Enable Microsoft Entra authentication on Azure SQL Database](<01_Enable_Microsoft_Entra_authenticat.md>) · [Provision Azure-SSIS IR with PowerShell →](<03_Provision_Azure_SSIS_IR_with_Power.md>) · section 2/4 of [Enable Microsoft Entra authentication for Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This article describes how to enable Microsoft Entra authentication with the specified system/user-assigned managed identity for Azure Data Factory to create Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir](https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure SQL Managed Instance supports creating a database with the specified system/user-assigned managed identity for your ADF directly. You need not join the specified system/user-assigned managed identity for your ADF to a Microsoft Entra group nor create a contained user representing that group in Azure SQL Managed Instance.

<a name='configure-azure-ad-authentication-for-azure-sql-managed-instance'></a>

### Configure Microsoft Entra authentication for Azure SQL Managed Instance

Follow the steps in [Provision a Microsoft Entra administrator for Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-configure#provision-azure-ad-admin-sql-managed-instance).

### Add the specified system/user-assigned managed identity for your ADF or Azure Synapse as a user in Azure SQL Managed Instance

For this next step, you need [SSMS](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms).

1. Start SSMS.

2. Connect to Azure SQL Managed Instance using SQL Server account that is a **sysadmin**. This is a temporary limitation that will be removed once the support for Microsoft Entra server principals (logins) on Azure SQL Managed Instance becomes generally available. You'll see the following error if you try to use a Microsoft Entra admin account to create the login: *Msg 15247, Level 16, State 1, Line 1 User doesn't have permission to perform this action*.

3. In the **Object Explorer**, expand the **Databases** -> **System Databases** folder.

4. Right-click on **master** database and select **New query**.

5. In the query window, execute the following T-SQL script to add the specified system/user-assigned managed identity for your ADF as a user.

   ```sql
   CREATE LOGIN [{your managed identity name}] FROM EXTERNAL PROVIDER
   ALTER SERVER ROLE [dbcreator] ADD MEMBER [{your managed identity name}]
   ALTER SERVER ROLE [securityadmin] ADD MEMBER [{your managed identity name}]
   ```

   If you use the system managed identity for your ADF, then *your managed identity name* should be your ADF name. If you use a user-assigned managed identity for your ADF, then *your managed identity name* should be the specified user-assigned managed identity name.
    
   The command should complete successfully, granting the system/user-assigned managed identity for your ADF the ability to create a database (SSISDB).

6. If your SSISDB was created using SQL authentication and you want to switch to use Microsoft Entra authentication for your Azure-SSIS IR to access it, first make sure that the above steps to grant permissions to the **master** database have finished successfully. Then, right-click on the **SSISDB** database and select **New query**.

   1. In the query window, enter the following T-SQL command, and select **Execute** on the toolbar.

      ```sql
      CREATE USER [{your managed identity name}] FOR LOGIN [{your managed identity name}] WITH DEFAULT_SCHEMA = dbo
      ALTER ROLE db_owner ADD MEMBER [{your managed identity name}]
      ```

      The command should complete successfully, granting the system/user-assigned managed identity for your ADF the ability to access SSISDB.

## Provision Azure-SSIS IR in Azure portal/ADF app

When you provision your Azure-SSIS IR in Azure portal/ADF app, on the **Deployment settings** page, select the **Create SSIS catalog (SSISDB) hosted by Azure SQL Database server/Managed Instance to store your projects/packages/environments/execution logs** check box and select either the **Use Microsoft Entra authentication with the system managed identity for Data Factory** or **Use Microsoft Entra authentication with a user-assigned managed identity for Data Factory** check box to choose Microsoft Entra authentication method for Azure-SSIS IR to access your database server that hosts SSISDB.

For more information, see [Create an Azure-SSIS IR in ADF](<../create_azure_ssis_integration_runtime.md>).
