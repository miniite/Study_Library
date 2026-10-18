---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using PowerShell - Create a data factory

[← Prerequisites](<01_Prerequisites.md>) · [Create a linked service →](<03_Create_a_linked_service.md>) · section 2/6 of [Quickstart: Create an Azure Data Factory using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Create an Azure Data Factory using PowerShell to copy data from one location in Azure Blob storage to another location.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-powershell](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Define a variable for the resource group name that you use in PowerShell commands later. Copy the following command text to PowerShell, specify a name for the [Azure resource group](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview) in double quotes, and then run the command. For example: `"ADFQuickStartRG"`.

    ```powershell
    $resourceGroupName = "ADFQuickStartRG";
    ```

    If the resource group already exists, you might not want to overwrite it. Assign a different value to the `$ResourceGroupName` variable and run the command again

2. To create the Azure resource group, run the following command:

    ```powershell
    $ResGrp = New-AzResourceGroup $resourceGroupName -location 'East US'
    ```

    If the resource group already exists, you might not want to overwrite it. Assign a different value to the `$ResourceGroupName` variable and run the command again.

3. Define a variable for the data factory name. 

    > **Important**
    >  Update the data factory name to be globally unique. For example, ADFTutorialFactorySP1127.

    ```powershell
    $dataFactoryName = "ADFQuickStartFactory";
    ```

4. To create the data factory, run the following **Set-AzDataFactoryV2** cmdlet, using the Location and ResourceGroupName property from the $ResGrp variable:

    ```powershell
    $DataFactory = Set-AzDataFactoryV2 -ResourceGroupName $ResGrp.ResourceGroupName `
        -Location $ResGrp.Location -Name $dataFactoryName
    ```

Note the following points:

* The name of the Azure Data Factory must be globally unique. If you receive the following error, change the name and try again.

    ```
    The specified Data Factory name 'ADFv2QuickStartDataFactory' is already in use. Data Factory names must be globally unique.
    ```

* To create Data Factory instances, the user account you use to sign in to Azure must be a member of **contributor** or **owner** roles, or an **administrator** of the Azure subscription.

* For a list of Azure regions in which Data Factory is currently available, select the regions that interest you on the following page, and then expand **Analytics** to locate **Data Factory**: [Products available by region](https://azure.microsoft.com/global-infrastructure/services/). The data stores (Azure Storage, Azure SQL Database, etc.) and computes (HDInsight, etc.) used by data factory can be in other regions.
