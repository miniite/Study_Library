---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure/04_Provision_an_Azure_SSIS_integratio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision the Azure-SSIS integration runtime in Azure Data Factory - Provision an Azure-SSIS integration runtime - Deployment settings page

[← Provision an Azure-SSIS integration runtime - General settings page](<03_Provision_an_Azure_SSIS_integratio.md>) · [Provision an Azure-SSIS integration runtime - Advanced settings page →](<05_Provision_an_Azure_SSIS_integratio.md>) · section 4/7 of [Provision the Azure-SSIS integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to provision the Azure-SSIS integration runtime in Azure Data Factory so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the **Deployment settings** page of **Integration runtime setup** pane, you have the options to create SSISDB and or Azure-SSIS IR package stores.

#### Creating SSISDB

On the **Deployment settings** page of **Integration runtime setup** pane, select the **Create SSIS catalog (SSISDB) hosted by Azure SQL Database server/Managed Instance to store your projects/packages/environments/execution logs** check box in below scenarios:
 - Project Deployment Model. You deploy your packages into SSISDB.
 - Regardless of deployment model, using SQL Server Agent hosted by Azure SQL Managed Instance to orchestrate/schedule your package executions. 
 
    For more information, see [Schedule SSIS package executions via  Azure SQL Managed Instance Agent](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/_index.md>).

In below scenario, there is no need to create SSISDB nor select the check box:
 - Package Deployment Model and not using SQL Server Agent hosted by Azure SQL Managed Instance to orchestrate/schedule your package execution. 
 
    You deploy your packages into file system, Azure Files, or SQL Server database (MSDB) hosted by Azure SQL Managed Instance (Package Deployment Model), and use Data Factory pipeline to orchestrate/schedule your package executions.
   
If you select the check box, complete the following steps to bring your own database server to host SSISDB that we'll create and manage on your behalf.

   ![Deployment settings for SSISDB](<../../_media/deployment_settings_583eb5.png>)
   
   1. For **Subscription**, select the Azure subscription that has your database server to host SSISDB. 

   1. For **Location**, select the location of your database server to host SSISDB. We recommend that you select the same location of your integration runtime.

   1. For **Catalog Database Server Endpoint**, select the endpoint of your database server to host SSISDB. 
   
      Based on the selected database server, the SSISDB instance can be created on your behalf as a single database, as part of an elastic pool, or in a managed instance. It can be accessible in a public network or by joining a virtual network. For guidance in choosing the type of database server to host SSISDB, see [Compare SQL Database and SQL Managed Instance](https://learn.microsoft.com/en-us/azure/data-factory/../data-factory/create-azure-ssis-integration-runtime#comparison-of-sql-database-and-sql-managed-instance).   

      If you select an Azure SQL Database server with IP firewall rules/virtual network service endpoints or a managed instance with private endpoint to host SSISDB, or if you require access to on-premises data without configuring a self-hosted IR, you need to join your Azure-SSIS IR to a virtual network. For more information, see [Create an Azure-SSIS IR in a virtual network](<../../08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime.md>).

   1. Select either the **Use Microsoft Entra authentication with the system managed identity for Data Factory** or **Use Microsoft Entra authentication with a user-assigned managed identity for Data Factory** check box to choose Microsoft Entra authentication method for Azure-SSIS IR to access your database server that hosts SSISDB. Don't select any of the check boxes to choose SQL authentication method instead.

      If you select any of the check boxes, you'll need to add the specified system/user-assigned managed identity for your data factory into a Microsoft Entra group with access permissions to your database server. If you select the **Use Microsoft Entra authentication with a user-assigned managed identity for Data Factory** check box, you can then select any existing credentials created using your specified user-assigned managed identities or create new ones. For more information, see [Create an Azure-SSIS IR with Microsoft Entra authentication](<../../08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime.md>).

   1. For **Admin Username**, enter the SQL authentication username for your database server that hosts SSISDB. 

   1. For **Admin Password**, enter the SQL authentication password for your database server that hosts SSISDB. 

   1. Select the **Use dual standby Azure-SSIS Integration Runtime pair with SSISDB failover** check box to configure a dual standby Azure SSIS IR pair that works in sync with Azure SQL Database/Managed Instance failover group for business continuity and disaster recovery (BCDR).
   
      If you select the check box, enter a name to identify your pair of primary and secondary Azure-SSIS IRs in the **Dual standby pair name** text box. You need to enter the same pair name when creating your primary and secondary Azure-SSIS IRs.

      For more information, see [Configure your Azure-SSIS IR for BCDR](<../../08_Integration_Runtime_and_SSIS/configure_bcdr_azure_ssis_integration_runtime/_index.md>).

   1. For **Catalog Database Service Tier**, select the service tier for your database server to host SSISDB. Select the Basic, Standard, or Premium tier, or select an elastic pool name.

Select **Test connection** when applicable and if it's successful, select **Continue**.

#### Creating Azure-SSIS IR package stores

On the **Deployment settings** page of **Integration runtime setup** pane, if you want to manage your packages that are deployed into MSDB, file system, or Azure Files (Package Deployment Model) with Azure-SSIS IR package stores, select the **Create package stores to manage your packages that are deployed into file system/Azure Files/SQL Server database (MSDB) hosted by Azure SQL Managed Instance** check box.
   
Azure-SSIS IR package store allows you to import/export/delete/run packages and monitor/stop running packages via SSMS similar to the [legacy SSIS package store](https://learn.microsoft.com/en-us/sql/integration-services/service/package-management-ssis-service). For more information, see [Manage SSIS packages with Azure-SSIS IR package stores](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_package_store/_index.md>).
   
If you select this check box, you can add multiple package stores to your Azure-SSIS IR by selecting **New**. Conversely, one package store can be shared by multiple Azure-SSIS IRs.

![Deployment settings for MSDB/file system/Azure Files](<../../_media/deployment_settings2_c52c98.png>)

On the **Add package store** pane, complete the following steps.
   
   1. For **Package store name**, enter the name of your package store. 

   1. For **Package store linked service**, select your existing linked service that stores the access information for file system/Azure Files/Azure SQL Managed Instance where your packages are deployed or create a new one by selecting **New**. On the **New linked service** pane, complete the following steps. 

      > **Note**
      > You can use either **Azure File Storage** or **File System** linked services to access Azure Files. If you use **Azure File Storage** linked service, Azure-SSIS IR package store supports only **Basic** (not **Account key** nor **SAS URI**) authentication method for now. 

      ![Deployment settings for linked services](<../../_media/deployment_settings_linked_service_dcc78b.png>)

      1. For **Name**, enter the name of your linked service. 
         
      1. For **Description**, enter the description of your linked service. 
         
      1. For **Type**, select **Azure File Storage**, **Azure SQL Managed Instance**, or **File System**.

      1. You can ignore **Connect via integration runtime**, since we always use your Azure-SSIS IR to fetch the access information for package stores.
      
      1. If you select **Azure File Storage**,  for **Authentication method**, select **Basic**, and then complete the following steps. 

         1. For **Account selection method**, select **From Azure subscription** or **Enter manually**.
         
         1. If you select **From Azure subscription**, select the relevant **Azure subscription**, **Storage account name**, and **File share**.
            
         1. If you select **Enter manually**, enter `\\<storage account name>.file.core.windows.net\<file share name>` for **Host**, `Azure\<storage account name>` for **Username**, and `<storage account key>` for **Password** or select your **Azure Key Vault** where it's stored as a secret.

      1. If you select **Azure SQL Managed Instance**, complete the following steps. 

         1. Select **Connection string** or your **Azure Key Vault** where it's stored as a secret.
         
         1. If you select **Connection string**, complete the following steps. 
             1. For **Account selection method**, if you choose **From Azure subscription**, select the relevant **Azure subscription**, **Server name**, **Endpoint type** and **Database name**. If you choose **Enter manually**, complete the following steps. 
                1.  For **Fully qualified domain name**, enter `<server name>.<dns prefix>.database.windows.net` or `<server name>.public.<dns prefix>.database.windows.net,3342` as the private or public endpoint of your Azure SQL Managed Instance, respectively. If you enter the private endpoint, **Test connection** isn't applicable, since ADF UI can't reach it.

                1. For **Database name**, enter `msdb`.
               
            1. For **Authentication type**, select **SQL Authentication**, **Managed Identity**, **Service Principal**, or **User-Assigned Managed Identity**.

                - If you select **SQL Authentication**, enter the relevant **Username** and **Password** or select your **Azure Key Vault** where it's stored as a secret.

                -  If you select **Managed Identity**, grant the system managed identity for your ADF access to your Azure SQL Managed Instance.

                - If you select **Service Principal**, enter the relevant **Service principal ID** and **Service principal key** or select your **Azure Key Vault** where it's stored as a secret.
                
                -  If you select **User-Assigned Managed Identity**, grant the specified user-assigned managed identity for your ADF access to your Azure SQL Managed Instance. You can then select any existing credentials created using your specified user-assigned managed identities or create new ones.

      1. If you select **File system**, enter the UNC path of folder where your packages are deployed for **Host**, as well as the relevant **Username** and **Password** or select your **Azure Key Vault** where it's stored as a secret.

      1. Select **Test connection** when applicable and if it's successful, select **Create**.

   1. Your added package stores will appear on the **Deployment settings** page. To remove them, select their check boxes, and then select **Delete**.

Select **Test connection** when applicable and if it's successful, select **Continue**.
