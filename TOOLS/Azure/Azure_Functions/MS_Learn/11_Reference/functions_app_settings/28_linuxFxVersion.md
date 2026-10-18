---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/28_linuxFxVersion"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - linuxFxVersion

[← WEBSITE\_TIME\_ZONE](<27_WEBSITE_TIME_ZONE.md>) · [vnetContentShareEnabled →](<29_vnetContentShareEnabled.md>) · section 28/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For function apps running on Linux, `linuxFxVersion` indicates the language and version for the language-specific worker process. This information is used, along with [`FUNCTIONS_EXTENSION_VERSION`](#functions_extension_version), to determine which specific Linux container image is installed to run your function app. This setting can be set to a predefined value or a custom image URI.

This value is set for you when you create your Linux function app. You might need to set it for ARM template and Bicep deployments and in certain upgrade scenarios. 

### Valid linuxFxVersion values

You can use the following Azure CLI command to see a table of current `linuxFxVersion` values:

```azurecli-interactive
az functionapp list-runtimes --os linux --query "[].{stack:join(' ', [runtime, version]), LinuxFxVersion:linux_fx_version, SupportedFunctionsVersions:to_string(supported_functions_versions[])}" --output table
```

The previous command requires you to upgrade to version 2.40 of the Azure CLI.  

Some managed Linux image updates use a three-part value in the format `<LANGUAGE>|<VERSION>|<IMAGE_VERSION>`. These values explicitly select the Linux distribution and aren't returned by the preceding command. For supported values and update instructions for affected Python and Java apps, see [Update the managed Linux image](<../../06_Hosting_Scale_and_Networking/set_runtime_version/05_Update_the_managed_Linux_image.md#update-the-managed-linux-image>).

### Custom images

When you create and maintain your own custom Linux container for your function app, the `linuxFxVersion` value is instead in the format `DOCKER|<IMAGE_URI>`, as in the following example:

```
linuxFxVersion = "DOCKER|contoso.com/azurefunctionsimage:v1.0.0"
```
This example indicates the registry source of the deployed container. For more information, see [Working with containers and Azure Functions](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>).

> **Important**
> When you create your own containers, you're required to keep the base image of your container updated to the latest supported base image. Supported base images for Azure Functions are language-specific. See the [Azure Functions base image repos](https://mcr.microsoft.com/catalog?search=functions). 
>
> The Functions team is committed to publishing monthly updates for these base images. Regular updates include the latest minor version updates and security fixes for both the Functions runtime and languages. You should regularly update your container from the latest base image and redeploy the updated version of your container. For more information, see [Maintaining custom containers](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/container-concepts#maintaining-custom-containers).

## netFrameworkVersion

Sets the specific version of .NET for C# functions. For more information, see [Update your function app in Azure](<../../10_Migration_Guides/migrate_version_3_version_4/13_Update_your_function_app_in_Azure.md#update-your-function-app-in-azure>).

## powerShellVersion

Sets the specific version of PowerShell on which your functions run. For more information, see [Changing the PowerShell version](<../../04_Languages_and_Development/functions_reference_powershell/07_PowerShell_versions.md#changing-the-powershell-version>). 

When running locally, you instead use the [`FUNCTIONS_WORKER_RUNTIME_VERSION`](<../../04_Languages_and_Development/functions_reference_powershell/07_PowerShell_versions.md#running-local-on-a-specific-version>) setting in the local.settings.json file.
