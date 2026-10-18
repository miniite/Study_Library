---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_connector_format/01_Azure_Blob_Storage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot connector and format issues in mapping data flows in Azure Data Factory - Azure Blob Storage

[← overview](<_index.md>) · [Azure Cosmos DB and JSON format →](<02_Azure_Cosmos_DB_and_JSON_format.md>) · section 1/11 of [Troubleshoot connector and format issues in mapping data flows in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn how to troubleshoot data flow problems related to connector and format in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Account Storage type (general purpose v1) doesn't support service principal and MI authentication

#### Symptoms

In data flows, if you use Azure Blob Storage (general purpose v1) with the service principal or MI authentication, you might encounter the following error message:

`com.microsoft.dataflow.broker.InvalidOperationException: ServicePrincipal and MI auth are not supported if blob storage kind is Storage (general purpose v1)`

#### Cause

When you use the Azure Blob linked service in data flows, the managed identity or service principal authentication isn't supported when the account kind is empty or **Storage**. This situation is shown in Image 1 and Image 2 below.

Image 1: The account kind in the Azure Blob Storage linked service

![Screenshot that shows the storage account kind in the Azure Blob Storage linked service.](<../../_media/storage_account_kind_422bac.png>) 

Image 2: Storage account page

![Screenshot that shows storage account page.](<../../_media/storage_account_page_1ae9cc.png>) 

#### Recommendation

To solve this issue, refer to the following recommendations:

- If the storage account kind is **None** in the Azure Blob linked service, specify the proper account kind, and refer to Image 3 that follows to accomplish it. Furthermore, refer to Image 2 to get the storage account kind, and check and confirm the account kind isn't Storage (general purpose v1).

    Image 3: Specify the storage account kind in the Azure Blob Storage linked service

    ![Screenshot that shows how to specify storage account kind in Azure Blob Storage linked service.](<../../_media/specify_storage_account_kind_822612.png>) 
    

- If the account kind is Storage (general purpose v1), upgrade your storage account to the **general purpose v2** or choose a different authentication.

    Image 4: Upgrade the storage account to general purpose v2

    ![Screenshot that shows how to upgrade the storage account to general purpose v2.](<../../_media/upgrade_storage_account_15c983.png>)
