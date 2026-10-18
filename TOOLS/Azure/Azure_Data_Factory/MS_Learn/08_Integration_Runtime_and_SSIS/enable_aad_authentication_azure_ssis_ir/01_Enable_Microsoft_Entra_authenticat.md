---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/enable_aad_authentication_azure_ssis_ir/01_Enable_Microsoft_Entra_authenticat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Microsoft Entra authentication for Azure-SSIS integration runtime - Enable Microsoft Entra authentication on Azure SQL Database

[← overview](<_index.md>) · [Enable Microsoft Entra authentication on Azure SQL Managed Instance →](<02_Enable_Microsoft_Entra_authenticat.md>) · section 1/4 of [Enable Microsoft Entra authentication for Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This article describes how to enable Microsoft Entra authentication with the specified system/user-assigned managed identity for Azure Data Factory to create Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir](https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure SQL Database supports creating a database with a Microsoft Entra user. First, you need to create a Microsoft Entra group with the specified system/user-assigned managed identity for your ADF as a member. Next, you need to set a Microsoft Entra user as the Active Directory admin for your Azure SQL Database server and then connect to it on SQL Server Management Studio (SSMS) using that user. Finally, you need to create a contained user representing the Microsoft Entra group, so the specified system/user-assigned managed identity for your ADF can be used by Azure-SSIS IR to create SSISDB on your behalf.

<a name='create-an-azure-ad-group-with-the-specified-systemuser-assigned-managed-identity-for-your-adf-as-a-member'></a>

### Create a Microsoft Entra group with the specified system/user-assigned managed identity for your ADF as a member

You can use an existing Microsoft Entra group or create a new one using Microsoft Entra PowerShell.

1. Install the [Microsoft Entra PowerShell](https://learn.microsoft.com/en-us/powershell/entra-powershell/installation) module.

2. Sign in using `Connect-Entra`, run the following cmdlet to create a group, and save it in a variable:

   ```powershell
   $Group = New-EntraGroup -DisplayName "SSISIrGroup" `
                             -MailEnabled $false `
                             -SecurityEnabled $true `
                             -MailNickName "NotSet"
   ```

   The result looks like the following example, which also displays the variable value:

   ```powershell
   $Group

   ObjectId DisplayName Description
   -------- ----------- -----------
   6de75f3c-8b2f-4bf4-b9f8-78cc60a18050 SSISIrGroup
   ```

3. Add the specified system/user-assigned managed identity for your ADF to the group. You can follow the [Managed identity for Data Factory or Azure Synapse](<../../12_Security/data_factory_service_identity/_index.md>) article to get the Object ID of specified system/user-assigned managed identity for your ADF (for example, aaaaaaaa-0000-1111-2222-bbbbbbbbbbbb, but don't use the Application ID for this purpose).

   ```powershell
   Add-EntraGroupMember -GroupId $Group.ObjectId -MemberId aaaaaaaa-0000-1111-2222-bbbbbbbbbbbb
   ```

   You can also check the group membership afterwards.

   ```powershell
   Get-EntraGroupMember -GroupId $Group.ObjectId
   ```

<a name='configure-azure-ad-authentication-for-azure-sql-database'></a>

### Configure Microsoft Entra authentication for Azure SQL Database

You can [Configure and manage Microsoft Entra authentication for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-configure) using the following steps:

1. In Azure portal, select **All services** -> **SQL servers** from the left-hand navigation.

2. Select your Azure SQL Database server to be configured with Microsoft Entra authentication.

3. In the **Settings** section of the blade, select **Active Directory admin**.

4. In the command bar, select **Set admin**.

5. Select a Microsoft Entra user account to be made administrator of the server, and then select **Select.**

6. In the command bar, select **Save.**

<a name='create-a-contained-user-in-azure-sql-database-representing-the-azure-ad-group'></a>

### Create a contained user in Azure SQL Database representing the Microsoft Entra group

For this next step, you need [SSMS](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms).

1. Start SSMS.

2. In the **Connect to Server** dialog, enter your server name in the **Server name** field.

3. In the **Authentication** field, select **Active Directory - Universal with MFA support** (you can also use the other two Active Directory authentication types, see [Configure and manage Microsoft Entra authentication for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-configure)).

4. In the **User name** field, enter the name of Microsoft Entra account that you set as the server administrator, for example, testuser@xxxonline.com.

5. Select **Connect** and complete the sign-in process.

6. In the **Object Explorer**, expand the **Databases** -> **System Databases** folder.

7. Right-click on **master** database and select **New query**.

8. In the query window, enter the following T-SQL command, and select **Execute** on the toolbar.

   ```sql
   CREATE USER [SSISIrGroup] FROM EXTERNAL PROVIDER
   ```

   The command should complete successfully, creating a contained user to represent the group.

9. Clear the query window, enter the following T-SQL command, and select **Execute** on the toolbar.

   ```sql
   ALTER ROLE dbmanager ADD MEMBER [SSISIrGroup]
   ```

   The command should complete successfully, granting the contained user the ability to create a database (SSISDB).

10. If your SSISDB was created using SQL authentication and you want to switch to use Microsoft Entra authentication for your Azure-SSIS IR to access it, first make sure that the above steps to grant permissions to the **master** database have finished successfully. Then, right-click on the **SSISDB** database and select **New query**.

    1. In the query window, enter the following T-SQL command, and select **Execute** on the toolbar.

       ```sql
       CREATE USER [SSISIrGroup] FROM EXTERNAL PROVIDER
       ```

       The command should complete successfully, creating a contained user to represent the group.

    2. Clear the query window, enter the following T-SQL command, and select **Execute** on the toolbar.

       ```sql
       ALTER ROLE db_owner ADD MEMBER [SSISIrGroup]
       ```

       The command should complete successfully, granting the contained user the ability to access SSISDB.

<a name='enable-azure-ad-authentication-on-azure-sql-managed-instance'></a>
