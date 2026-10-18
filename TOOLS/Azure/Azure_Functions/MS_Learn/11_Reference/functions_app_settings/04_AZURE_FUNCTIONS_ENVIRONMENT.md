---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/04_AZURE_FUNCTIONS_ENVIRONMENT"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - AZURE_FUNCTIONS_ENVIRONMENT

[← APPLICATIONINSIGHTS_CONNECTION_STRING](<03_APPLICATIONINSIGHTS_CONNECTION_STR.md>) · [AzureFunctionsWebHost__hostid →](<05_AzureFunctionsWebHost_hostid.md>) · section 4/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configures the runtime [hosting environment](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.environments) of the function app when running in Azure. This value is read during initialization. The runtime accepts only these values:

| Value | Description |
| --- | --- | 
| `Production` | Represents a production environment, with reduced logging and full performance optimizations. This value is the default when `AZURE_FUNCTIONS_ENVIRONMENT` either isn't set or is set to an unsupported value.  | 
| `Staging` | Represents a staging environment, such as when running in a [staging slot](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>). |
| `Development` | A development environment supports more verbose logging and other reduced performance optimizations. The Azure Functions Core Tools sets `AZURE_FUNCTIONS_ENVIRONMENT` to `Development` when running on your local computer. This setting can't be overridden in the local.settings.json file.  | 

Use this setting instead of `ASPNETCORE_ENVIRONMENT` when you need to change the runtime environment in Azure to something other than `Production`. For more information, see [Environment-based Startup class and methods](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/environments#environments).

## AzureFunctionsJobHost__\*

Application settings can override [host.json](<../functions_host_json/_index.md>) settings in the current environment. These overrides are expressed as application settings named `AzureFunctionsJobHost__path__to__setting`. For more information, see [Override host.json values](<../functions_host_json/10_Override_host_json_values.md#override-hostjson-values>).
