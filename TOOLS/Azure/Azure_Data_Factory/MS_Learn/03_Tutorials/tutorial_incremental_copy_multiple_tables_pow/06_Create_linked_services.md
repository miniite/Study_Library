---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_pow/06_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell - Create linked services

[← Install the integration runtime tool](<05_Install_the_integration_runtime_to.md>) · [Create datasets →](<07_Create_datasets.md>) · section 6/13 of [Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create linked services in a data factory to link your data stores and compute services to the data factory. In this section, you create linked services to your SQL Server database and your database in Azure SQL Database.

### Create the SQL Server linked service

In this step, you link your SQL Server database to the data factory.

1. Create a JSON file named **SqlServerLinkedService.json** in the C:\ADFTutorials\IncCopyMultiTableTutorial folder (create the local folders if they don't already exist) with the following content. Select the right section based on the authentication you use to connect to SQL Server.

   > **Important**
   > Select the right section based on the authentication you use to connect to SQL Server.

   If you use SQL authentication, copy the following JSON definition:

   ```json
    {
        "name":"SqlServerLinkedService",
        "properties":{
            "annotations":[

            ],
            "type":"SqlServer",
            "typeProperties":{
                "connectionString":"integrated security=False;data source=<servername>;initial catalog=<database name>;user id=<username>;Password=<password>"
            },
            "connectVia":{
                "referenceName":"<integration runtime name>",
                "type":"IntegrationRuntimeReference"
            }
        }
    }
   ```

    If you use Windows authentication, copy the following JSON definition:

   ```json
    {
        "name":"SqlServerLinkedService",
        "properties":{
            "annotations":[

            ],
            "type":"SqlServer",
            "typeProperties":{
                "connectionString":"integrated security=True;data source=<servername>;initial catalog=<database name>",
                "userName":"<username> or <domain>\\<username>",
                "password":{
                    "type":"SecureString",
                    "value":"<password>"
                }
            },
            "connectVia":{
                "referenceName":"<integration runtime name>",
                "type":"IntegrationRuntimeReference"
            }
        }
    }
   ```

    > **Important**
    > - Select the right section based on the authentication you use to connect to SQL Server.
    > - Replace &lt;integration runtime name> with the name of your integration runtime.
    > - Replace &lt;servername>, &lt;databasename>, &lt;username>, and &lt;password> with values of your SQL Server database before you save the file.
    > - If you need to use a slash character (`\`) in your user account or server name, use the escape character (`\`). An example is `mydomain\\myuser`.

2. In PowerShell, run the following cmdlet to switch to the C:\ADFTutorials\IncCopyMultiTableTutorial folder.

   ```powershell
   Set-Location 'C:\ADFTutorials\IncCopyMultiTableTutorial'
   ```

3. Run the **Set-AzDataFactoryV2LinkedService** cmdlet to create the linked service AzureStorageLinkedService. In the following example, you pass values for the *ResourceGroupName* and *DataFactoryName* parameters:

   ```powershell
   Set-AzDataFactoryV2LinkedService -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "SqlServerLinkedService" -File ".\SqlServerLinkedService.json"
   ```

   Here is the sample output:

   ```console
   LinkedServiceName : SqlServerLinkedService
   ResourceGroupName : <ResourceGroupName>
   DataFactoryName   : <DataFactoryName>
   Properties        : Microsoft.Azure.Management.DataFactory.Models.SqlServerLinkedService
   ```

### Create the SQL Database linked service

1. Create a JSON file named **AzureSQLDatabaseLinkedService.json** in C:\ADFTutorials\IncCopyMultiTableTutorial folder with the following content. (Create the folder ADF if it doesn't already exist.) Replace &lt;servername&gt;, &lt;database name&gt;, &lt;user name&gt;, and &lt;password&gt; with the name of your SQL Server database, name of your database, user name, and password before you save the file.

   ```json
    {
        "name":"AzureSQLDatabaseLinkedService",
        "properties":{
            "annotations":[

            ],
            "type":"AzureSqlDatabase",
            "typeProperties":{
                "connectionString":"integrated security=False;encrypt=True;connection timeout=30;data source=<servername>.database.windows.net;initial catalog=<database name>;user id=<user name>;Password=<password>;"
            }
        }
    }
   ```

2. In PowerShell, run the **Set-AzDataFactoryV2LinkedService** cmdlet to create the linked service AzureSQLDatabaseLinkedService.

   ```powershell
   Set-AzDataFactoryV2LinkedService -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "AzureSQLDatabaseLinkedService" -File ".\AzureSQLDatabaseLinkedService.json"
   ```

   Here is the sample output:

   ```console
   LinkedServiceName : AzureSQLDatabaseLinkedService
   ResourceGroupName : <ResourceGroupName>
   DataFactoryName   : <DataFactoryName>
   Properties        : Microsoft.Azure.Management.DataFactory.Models.AzureSqlDatabaseLinkedService
   ```
