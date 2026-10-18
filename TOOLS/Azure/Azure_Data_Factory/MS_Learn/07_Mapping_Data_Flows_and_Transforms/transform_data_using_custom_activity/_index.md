---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_custom_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom activities in an Azure Data Factory or Azure Synapse Analytics pipeline

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create custom activities by using .NET, and then use the activities in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> The Fabric equivalent of Custom activity is Azure Batch activity. For configuration details, see [Azure Batch activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-batch-activity).

There are two types of activities that you can use in an Azure Data Factory or Synapse pipeline.

- [Data movement activities](<../../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>) to move data between [supported source and sink data stores](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
- [Data transformation activities](<../transform_data/_index.md>) to transform data using compute services such as Azure HDInsight and Azure Batch.

To move data to/from a data store that the service does not support, or to transform/process data in a way that isn't supported by the service, you can create a **Custom activity** with your own data movement or transformation logic and use the activity in a pipeline. The custom activity runs your customized code logic on an **Azure Batch** pool of virtual machines.

See following articles if you are new to Azure Batch service:

* [Azure Batch basics](https://learn.microsoft.com/en-us/azure/data-factory/../batch/batch-technical-overview) for an overview of the Azure Batch service.
* [New-AzBatchAccount](https://learn.microsoft.com/en-us/powershell/module/az.batch/New-azBatchAccount) cmdlet to create an Azure Batch account (or) [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../batch/batch-account-create-portal) to create the Azure Batch account using Azure portal. See [Using PowerShell to manage Azure Batch Account](https://learn.microsoft.com/en-us/archive/blogs/windowshpc/using-azure-powershell-to-manage-azure-batch-account) article for detailed instructions on using the cmdlet.
* [New-AzBatchPool](https://learn.microsoft.com/en-us/powershell/module/az.batch/New-AzBatchPool) cmdlet to create an Azure Batch pool.

> **Important**
> When creating a new Azure Batch pool, ‘VirtualMachineConfiguration’ must be used and NOT ‘CloudServiceConfiguration'.

## Sections (read in order)

1. [Add custom activities to a pipeline with UI + Azure Batch linked service](<01_Add_custom_activities_to_a_pipelin.md>)
2. [Custom activity](<02_Custom_activity.md>)
3. [Passing objects and properties](<03_Passing_objects_and_properties.md>)
4. [Retrieve execution outputs](<04_Retrieve_execution_outputs.md>)
5. [Retrieve SecureString outputs](<05_Retrieve_SecureString_outputs.md>)
6. [Auto-scaling of Azure Batch](<06_Auto_scaling_of_Azure_Batch.md>)
