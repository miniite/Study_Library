---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/11_FUNCTIONS_EXTENSION_VERSION"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - FUNCTIONS\_EXTENSION\_VERSION

[← AzureWebJobsSecretStorageType](<10_AzureWebJobsSecretStorageType.md>) · [FUNCTIONS\_NODE\_BLOCK\_ON\_ENTRY\_POINT\_ERROR →](<12_FUNCTIONS_NODE_BLOCK_ON_ENTRY_POIN.md>) · section 11/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The version of the Functions runtime that hosts your function app. A tilde (`~`) with major version means use the latest version of that major version, for example, `~4`. When new minor versions of the same major version are available, they're automatically installed in the function app.

|Key|Sample value|
|---|------------|
|FUNCTIONS\_EXTENSION\_VERSION|`~4`|

Version 4 is currently the only supported Azure Functions runtime version.

A value of `~4` means that your app runs on version 4.x of the runtime. Runtime versions 2.x and 3.x are no longer supported. For more information, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).

If requested by support to pin your app to a specific minor version, use the full version number, for example, `4.0.12345`. For more information, see [How to target Azure Functions runtime versions](<../../06_Hosting_Scale_and_Networking/set_runtime_version/_index.md>).

## FUNCTIONS\_INPROC\_NET8\_ENABLED

Indicates whether to an app can use .NET 8 on the in-process model. To use .NET 8 on the in-process model, this value must be set to `1`. See [Updating to target .NET 8](<../../04_Languages_and_Development/functions_dotnet_class_library/01_Supported_versions.md#updating-to-target-net-8>) for complete instructions, including other required configuration values.

|Key|Sample value|
|---|------------|
|FUNCTIONS_INPROC_NET8_ENABLED|`1`|

Set to `0` to disable support for .NET 8 on the in-process model.
