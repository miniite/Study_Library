---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot error: "Azure Functions Runtime is unreachable"

**Learn page, split into 4 sections** · `article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot an invalid storage account. It describes various causes for a specific runtime error.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account](https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article helps you troubleshoot the following error string that appears in the Azure portal:

> "Error: Azure Functions Runtime is unreachable. Click here for details on storage configuration."

This issue occurs when the Functions runtime can't start. The most common reason for this is that the function app lost access to its storage account. For more information, see [Storage account requirements](<../storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>).

The rest of this article helps you troubleshoot specific causes of this error, including how to identify and resolve each case.

## Sections (read in order)

1. [Storage account was deleted + Storage account application settings were deleted](<01_Storage_account_was_deleted_Storag.md>)
2. [Storage account is inaccessible](<02_Storage_account_is_inaccessible.md>)
3. [App is behind a firewall](<03_App_is_behind_a_firewall.md>)
4. [Container image unavailable](<04_Container_image_unavailable.md>)
