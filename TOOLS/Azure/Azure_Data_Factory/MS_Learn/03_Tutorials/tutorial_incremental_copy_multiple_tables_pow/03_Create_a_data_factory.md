---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_pow/03_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell - Create a data factory

[← Prerequisites](<02_Prerequisites.md>) · [Create a self-hosted integration runtime →](<04_Create_a_self_hosted_integration_r.md>) · section 3/13 of [Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Define a variable for the resource group name that you use in PowerShell commands later. Copy the following command text to PowerShell, specify a name for the [Azure resource group](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview) in double quotation marks, and then run the command. An example is `"adfrg"`.

   ```powershell
   $resourceGroupName = "ADFTutorialResourceGroup";
   ```

    If the resource group already exists, you might not want to overwrite it. Assign a different value to the `$resourceGroupName` variable, and run the command again.

2. Define a variable for the location of the data factory.

   ```powershell
   $location = "East US"
   ```

3. To create the Azure resource group, run the following command:

   ```powershell
   New-AzResourceGroup $resourceGroupName $location
   ```

   If the resource group already exists, you might not want to overwrite it. Assign a different value to the `$resourceGroupName` variable, and run the command again.

4. Define a variable for the data factory name.

   > **Important**
    >  Update the data factory name to make it globally unique. An example is ADFIncMultiCopyTutorialFactorySP1127.

   ```powershell
   $dataFactoryName = "ADFIncMultiCopyTutorialFactory";
   ```

5. To create the data factory, run the following **Set-AzDataFactoryV2** cmdlet:

   ```powershell
   Set-AzDataFactoryV2 -ResourceGroupName $resourceGroupName -Location $location -Name $dataFactoryName
   ```

Note the following points:

* The name of the data factory must be globally unique. If you receive the following error, change the name and try again:

   ```powershell
   Set-AzDataFactoryV2 : HTTP Status Code: Conflict
   Error Code: DataFactoryNameInUse
   Error Message: The specified resource name 'ADFIncMultiCopyTutorialFactory' is already in use. Resource names must be globally unique.
   ```

* To create Data Factory instances, the user account you use to sign in to Azure must be a member of contributor or owner roles, or an administrator of the Azure subscription.

* For a list of Azure regions in which Data Factory is currently available, select the regions that interest you on the following page, and then expand **Analytics** to locate **Data Factory**: [Products available by region](https://azure.microsoft.com/global-infrastructure/services/). The data stores (Azure Storage, SQL Database, SQL Managed Instance, and so on) and computes (Azure HDInsight, etc.) used by the data factory can be in other regions.
