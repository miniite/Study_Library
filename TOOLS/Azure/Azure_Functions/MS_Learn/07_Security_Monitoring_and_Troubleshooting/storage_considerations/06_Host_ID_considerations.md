---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/06_Host_ID_considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Host ID considerations

[← Storage data encryption](<05_Storage_data_encryption.md>) · [Create an app without Azure Files →](<07_Create_an_app_without_Azure_Files.md>) · section 6/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The host ID considerations in this section don't apply to Flex Consumption. In this hosting plan, the host ID value is created in a way that avoids these potential issues.

Functions uses a host ID value to uniquely identify a particular function app in stored artifacts. By default, the runtime automatically generates this ID from the name of the function app, truncated to the first 32 characters. The runtime uses this ID when storing per-app correlation and tracking information in the linked storage account. When function apps have names longer than 32 characters and the first 32 characters are identical, this truncation can result in duplicate host ID values. When two function apps with identical host IDs use the same storage account, a host ID collision occurs because stored data can't be uniquely linked to the correct function app.

>**Note**
>The same kind of host ID collision can occur between a function app in a production slot and the same function app in a staging slot, when both slots use the same storage account.

In version 4.x of the Functions runtime, an error is logged and the host stops, resulting in a hard failure. For more information, see [HostID Truncation can cause collisions](https://github.com/Azure/azure-functions-host/issues/2015).

### Avoiding host ID collisions

Use the following strategies to avoid host ID collisions:

- Use separate storage accounts so that each colliding host writes to a different account.
- Rename one of your function apps so that its name is fewer than 32 characters, which changes the computed host ID for the app and removes the collision.
- Set an explicit host ID for one or more of the colliding apps. To learn more, see [Override the host ID](#override-the-host-id).

> **Important**
> Changing the storage account associated with an existing function app or changing the app's host ID can affect the behavior of existing functions. For example, a Blob storage trigger tracks whether it processes individual blobs by writing receipts under a specific host ID path in storage. When the host ID changes or you point to a new storage account, previously processed blobs could be reprocessed.

### Override the host ID

You can set an explicit host ID for your function app in the application settings by using the `AzureFunctionsWebHost__hostid` setting. For more information, see [AzureFunctionsWebHost__hostid](<../../11_Reference/functions_app_settings/_index.md>).

When a collision occurs between slots, you must set a specific host ID for each slot, including the production slot. You must also mark these settings as [deployment settings](<../../08_Deployment_and_Integration/functions_deployment_slots/04_Manage_settings.md#create-a-deployment-setting>) so they don't get swapped. To learn how to create app settings, see [Work with application settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>).
