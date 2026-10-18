---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/01_Important_considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Important considerations

[← overview](<_index.md>) · [Storage account requirements →](<02_Storage_account_requirements.md>) · section 1/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following facts regarding the storage accounts used by your function apps:

When you host your function app on the Consumption plan (Windows) or Premium plan, you store your function code and configuration files in Azure Files in the linked storage account. If you delete this storage account, you permanently delete the content. For more information, see [Storage account was deleted](<../functions_recover_storage_account/01_Storage_account_was_deleted_Storag.md#storage-account-was-deleted>).

- The storage account persists important data, such as function code, [access keys](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>), and other important service-related data. You must carefully manage access to the storage accounts used by function apps in the following ways:

  - Audit and limit the access of apps and users to the storage account based on a least-privilege model. Permissions to the storage account can come from [data actions in the assigned role](https://learn.microsoft.com/en-us/azure/azure-functions/../role-based-access-control/role-definitions#control-and-data-actions) or through permission to perform the [listKeys operation].

  - Monitor both control plane activity (such as retrieving keys) and data plane operations (such as writing to a blob) in your storage account. Consider maintaining storage logs in a location other than Azure Storage. For more information, see [Storage logs](#storage-logs). 

- If you use [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-overview), the task hub storage is especially security-sensitive because write access to it can be used to alter application behavior, including triggering arbitrary code execution. For more information, see [Secure your task hub storage](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-serialization-and-persistence#secure-your-task-hub-storage).
