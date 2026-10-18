---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a function app instance in Azure, you must provide access to a default Azure Storage account. The following diagram and table detail how Azure Functions uses services in the default storage account:

Select your hosting plan at the top of this article to view the storage guidance that applies to your function app.

![Diagram showing how Azure Functions uses different storage services within an Azure Storage account, including Blob storage, Files share, Queue storage, and Table storage.](<../../_media/functions_storage_services_792496.png>)

|Storage service  | Functions usage  |
|---------|---------|
| [Azure Blob storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction)     | Maintain bindings state and function keys<sup>1</sup>.<br/>Deployment source for apps that run in a [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>).<br/>Used by default for [task hubs in Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-hubs). <br/>Can be used to store function app code for [Linux Consumption remote build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>) or as part of [external package URL deployments](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>). |
| [Azure Files](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-files-introduction)<sup>2</sup>  | File share used to store and run your function app code in a [Consumption Plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) and [Premium Plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>). <br/> Maintain [extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).<br/>Store deployment logs.<br/>Supports [Managed dependencies in PowerShell](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#managed-dependencies-feature>). |
| [Azure Queue storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/queues/storage-queues-introduction)     | Used by default for [task hubs in Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-hubs). Used for failure and retry handling in [specific Azure Functions triggers](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/_index.md>). Used for object tracking by the [Blob storage trigger](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/_index.md>). |
| [Azure Table storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/tables/table-storage-overview)  |  Used by default for [task hubs in Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-hubs).<br/>Used for tracking [diagnostic events](<../functions_diagnostics.md>).  |

1. Blob storage is the default store for function keys, but you can [configure an alternate store](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).
1. Azure Files is set up by default, but you can [create an app without Azure Files](#create-an-app-without-azure-files) under certain conditions.

## Sections (read in order)

1. [Important considerations](<01_Important_considerations.md>)
2. [Storage account requirements](<02_Storage_account_requirements.md>)
3. [Storage account guidance](<03_Storage_account_guidance.md>)
4. [Working with blobs](<04_Working_with_blobs.md>)
5. [Storage data encryption](<05_Storage_data_encryption.md>)
6. [Host ID considerations](<06_Host_ID_considerations.md>)
7. [Create an app without Azure Files](<07_Create_an_app_without_Azure_Files.md>)
8. [Mount file shares](<08_Mount_file_shares.md>)
