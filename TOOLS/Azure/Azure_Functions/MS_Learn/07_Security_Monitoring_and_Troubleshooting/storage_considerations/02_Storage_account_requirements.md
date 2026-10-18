---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Storage account requirements

[← Important considerations](<01_Important_considerations.md>) · [Storage account guidance →](<03_Storage_account_guidance.md>) · section 2/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Storage accounts that you create during the function app creation process in the Azure portal work with the new function app. When you choose to use an existing storage account, the list provided doesn't include certain unsupported storage accounts. The following restrictions apply to storage accounts used by your function app. Ensure an existing storage account meets these requirements:

- You can't use a network-secured storage account when your function app is hosted in the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>).

- The account type must support Blob, Queue, and Table storage. Some storage accounts don't support queues and tables. These accounts include blob-only storage accounts and Azure Premium Storage. To learn more about storage account types, see [Storage account overview](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-overview).

- When you create your function app in the Azure portal, you can only choose an existing storage account in the same region as the function app that you create. This requirement is a performance optimization and not a strict limitation. To learn more, see [Storage account location](#storage-account-location).

- When you create your function app on a plan with [availability zone support](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions#availability-zone-support) enabled, only [zone-redundant storage accounts](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-redundancy#zone-redundant-storage) are supported.

When you use deployment automation to create your function app with a network-secured storage account, you must include specific networking configurations in your ARM template or Bicep file. If you don't include these settings and resources, your automated deployment might fail in validation. For ARM template and Bicep guidance, see [Secured deployments](<../../04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments.md#secured-deployments>). For an overview on configuring storage accounts with networking, see [How to use a secured storage account with Azure Functions](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/_index.md>).
