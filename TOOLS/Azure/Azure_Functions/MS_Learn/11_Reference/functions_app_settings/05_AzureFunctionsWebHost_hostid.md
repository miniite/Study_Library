---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/05_AzureFunctionsWebHost_hostid"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - AzureFunctionsWebHost__hostid

[← AZURE_FUNCTIONS_ENVIRONMENT](<04_AZURE_FUNCTIONS_ENVIRONMENT.md>) · [AzureWebJobsFeatureFlags →](<06_AzureWebJobsFeatureFlags.md>) · section 5/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sets the host ID for a given function app, which should be a unique ID. This setting overrides the automatically generated host ID value for your app. Use this setting only when you need to prevent host ID collisions between function apps that share the same storage account. 

A host ID must meet the following requirements:

- Be between 1 and 32 characters
- Contain only lowercase letters, numbers, and dashes
- Not start or end with a dash
- Not contain consecutive dashes 

An easy way to generate an ID is to take a GUID, remove the dashes, and make it lower case, such as by converting the GUID `1835D7B5-5C98-4790-815D-072CC94C6F71` to the value `1835d7b55c984790815d072cc94c6f71`.

|Key|Sample value|
|---|------------|
|AzureFunctionsWebHost__hostid|`myuniquefunctionappname123456789`|

For more information, see [Host ID considerations](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/06_Host_ID_considerations.md#host-id-considerations>).

## AzureWebJobsDisableHomepage

A value of `true` disables the default landing page that is shown for the root URL of a function app. The default value is `false`.

|Key|Sample value|
|---|------------|
|AzureWebJobsDisableHomepage|`true`|

When this app setting is omitted or set to `false`, a page similar to the following example is displayed in response to the URL `<functionappname>.azurewebsites.net`.

![Screenshot shows the Function App landing page.](<../../_media/function_app_landing_page_142dc8.png>)

## AzureWebJobsDotNetReleaseCompilation

`true` means use `Release` mode when compiling .NET code. `false` means use Debug mode. Default is `true`.

|Key|Sample value|
|---|------------|
|AzureWebJobsDotNetReleaseCompilation|`true`|
