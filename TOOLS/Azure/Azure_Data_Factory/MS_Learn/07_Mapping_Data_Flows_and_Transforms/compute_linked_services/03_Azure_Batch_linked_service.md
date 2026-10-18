---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/compute_linked_services/03_Azure_Batch_linked_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute environments supported by Azure Data Factory and Synapse pipelines - Azure Batch linked service

[← Azure HDInsight linked service](<02_Azure_HDInsight_linked_service.md>) · [Machine Learning Studio (classic) linked service →](<04_Machine_Learning_Studio_classic_li.md>) · section 3/8 of [Compute environments supported by Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn about compute environments that can be used with Azure Data Factory and Synapse Analytics pipelines (such as Azure HDInsight) to transform or process data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create an Azure Batch linked service to register a Batch pool of virtual machines (VMs) to a data or Synapse workspace. You can run Custom activity using Azure Batch.

See following articles if you are new to Azure Batch service:

* [Azure Batch basics](https://learn.microsoft.com/en-us/azure/data-factory/../batch/batch-technical-overview) for an overview of the Azure Batch service.
* [New-AzBatchAccount](https://learn.microsoft.com/en-us/powershell/module/az.batch/New-azBatchAccount) cmdlet to create an Azure Batch account (or) [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../batch/batch-account-create-portal) to create the Azure Batch account using Azure portal. See [Using PowerShell to manage Azure Batch Account](https://learn.microsoft.com/en-us/archive/blogs/windowshpc/using-azure-powershell-to-manage-azure-batch-account) article for detailed instructions on using the cmdlet.
* [New-AzBatchPool](https://learn.microsoft.com/en-us/powershell/module/az.batch/New-AzBatchPool) cmdlet to create an Azure Batch pool.

> **Important**
> When creating a new Azure Batch pool, ‘VirtualMachineConfiguration’ must be used and NOT ‘CloudServiceConfiguration'. 

### Example

```json
{
    "name": "AzureBatchLinkedService",
    "properties": {
      "type": "AzureBatch",
      "typeProperties": {
        "accountName": "batchaccount",
        "accessKey": {
          "type": "SecureString",
          "value": "access key"
        },
        "batchUri": "https://batchaccount.region.batch.azure.com",
        "poolName": "poolname",
        "linkedServiceName": {
          "referenceName": "StorageLinkedService",
          "type": "LinkedServiceReference"
        }
      },
      "connectVia": {
        "referenceName": "<name of Integration Runtime>",
        "type": "IntegrationRuntimeReference"
      }
    }
  }
```

### Properties
| Property          | Description                              | Required |
| ----------------- | ---------------------------------------- | -------- |
| type              | The type property should be set to **AzureBatch**. | Yes      |
| accountName       | Name of the Azure Batch account.         | Yes      |
| accessKey         | Access key for the Azure Batch account.  | Yes      |
| batchUri          | URL to your Azure Batch account, in format of https://*batchaccountname.region*.batch.azure.com. | Yes      |
| poolName          | Name of the pool of virtual machines.    | Yes      |
| linkedServiceName | Name of the Azure Storage linked service associated with this Azure Batch linked service. This linked service is used for staging files required to run the activity. | Yes      |
| connectVia        | The Integration Runtime to be used to dispatch the activities to this linked service. You can use Azure Integration Runtime or Self-hosted Integration Runtime. If not specified, it uses the default Azure Integration Runtime. | No       |
