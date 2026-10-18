---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account/02_Storage_account_is_inaccessible"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot error: "Azure Functions Runtime is unreachable" - Storage account is inaccessible

[← Storage account was deleted + Storage account application settings were deleted](<01_Storage_account_was_deleted_Storag.md>) · [App is behind a firewall →](<03_App_is_behind_a_firewall.md>) · section 2/4 of [Troubleshoot error: "Azure Functions Runtime is unreachable"](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to troubleshoot an invalid storage account. It describes various causes for a specific runtime error.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account](https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your function app must be able to access the storage account. Common issues that block a function app's access to a storage account are:

- The function app is deployed to your App Service Environment (ASE) without the correct network rules to allow traffic to and from the storage account.

- The storage account firewall is enabled and not configured to allow traffic to and from functions. For more information, see [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-network-security).

- Verify that the `allowSharedKeyAccess` setting is set to `true`, which is its default value. For more information, see [Prevent Shared Key authorization for an Azure Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/shared-key-authorization-prevent#verify-that-shared-key-access-is-not-allowed).

## Daily execution quota is full

If you have a daily execution quota configured, your function app is temporarily disabled, which causes many of the portal controls to become unavailable.

To verify the quota in the [Azure portal](https://portal.azure.com), select **Platform Features** > **Function App Settings** in your function app. If you're over the **Daily Usage Quota** that you set, the following message is displayed:

> "The Function App has reached daily usage quota and has been stopped until the next 24 hours time frame."

To resolve this issue, reset the quota to zero or increase the daily quota, and then restart your app. Otherwise, the execution of your app is blocked until the next day.
