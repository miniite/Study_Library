---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/27_WEBSITE_TIME_ZONE"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_TIME\_ZONE

[← WEBSITE\_SKIP\_CONTENTSHARE\_VALIDATION](<26_WEBSITE_SKIP_CONTENTSHARE_VALIDATI.md>) · [linuxFxVersion →](<28_linuxFxVersion.md>) · section 27/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Allows you to set the timezone for your function app.

|Key|OS|Sample value|
|---|--|------------|
|WEBSITE\_TIME\_ZONE|Windows|`Eastern Standard Time`|
|WEBSITE\_TIME\_ZONE|Linux|`America/New_York`|

The default time zone used with the CRON expressions is Coordinated Universal Time (UTC). To have your CRON expression based on another time zone, create an app setting for your function app named `WEBSITE_TIME_ZONE`. 

The value of this setting depends on the operating system and plan on which your function app runs.

|Operating system |Plan |Value |
|-|-|-|
| **Windows** |All | Set the value to the name of the desired time zone as given by the second line from each pair given by the Windows command `tzutil.exe /L` |
| **Linux** |Premium<br/>Dedicated |Set the value to the name of the desired time zone as shown in the [tz database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |

> **Note**
> `WEBSITE_TIME_ZONE` and `TZ` aren't currently supported when running on Linux in a [Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan) or [Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/consumption-plan) plan. In this case, the setting `WEBSITE_TIME_ZONE` or `TZ` can create SSL-related issues and cause metrics to stop working for your app.

For example, Eastern Time in the US (represented by `Eastern Standard Time` (Windows) or `America/New_York` (Linux)) currently uses UTC-05:00 during standard time and UTC-04:00 during daylight time. To have a timer trigger fire at 10:00 AM Eastern Time every day, create an app setting for your function app named `WEBSITE_TIME_ZONE`, set the value to `Eastern Standard Time` (Windows) or `America/New_York` (Linux), and then use the following NCRONTAB expression: 

```
"0 0 10 * * *"
```	

When you use `WEBSITE_TIME_ZONE`, the time is adjusted for time changes in the specific timezone, including daylight saving time and changes in standard time.

## WEBSITE\_USE\_PLACEHOLDER

Indicates whether to use a specific [cold start](<../../05_Triggers_and_Bindings/event_driven_scaling/02_Cold_start.md#cold-start>) optimization when running on the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>). Set to `0` to disable the cold-start optimization on the Consumption plan. 

|Key|Sample value|
|---|------------|
|WEBSITE_USE_PLACEHOLDER|`1`|

## WEBSITE_USE_PLACEHOLDER_DOTNETISOLATED

Indicates whether to use a specific [cold start](<../../05_Triggers_and_Bindings/event_driven_scaling/02_Cold_start.md#cold-start>) optimization when running .NET isolated worker process functions on the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>). Set to `0` to disable the cold-start optimization on the Consumption plan. 

|Key|Sample value|
|---|------------|
|WEBSITE_USE_PLACEHOLDER_DOTNETISOLATED|`1`|

## WEBSITE\_VNET\_ROUTE\_ALL

> **Important**
> WEBSITE_VNET_ROUTE_ALL is a legacy app setting that has been replaced by the [vnetRouteAllEnabled](#vnetrouteallenabled) site setting.

Indicates whether all outbound traffic from the app is routed through the virtual network. A setting value of `1` indicates that all application traffic is routed through the virtual network. You need this setting when configuring [Regional virtual network integration](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>) in the Elastic Premium and Dedicated hosting plans. It's also used when a [virtual network NAT gateway is used to define a static outbound IP address](<../../03_Tutorials/functions_how_to_use_nat_gateway/_index.md>).

|Key|Sample value|
|---|------------|
|WEBSITE\_VNET\_ROUTE\_ALL|`1`|

## WEBSITES_ENABLE_APP_SERVICE_STORAGE

Indicates whether the `/home` directory is shared across scaled instances, with a default value of `true`. You should set this value to `false` when deploying your function app in a container.

## App Service site settings

Some configurations must be maintained at the App Service level as site settings, such as language versions. These settings are managed in the Azure portal, by using REST APIs, or by using Azure CLI or Azure PowerShell. The following are site settings that could be required, depending on your runtime language, OS, and versions.

## AcrUseManagedIdentityCreds

Indicates whether the image is obtained from an Azure Container Registry instance using managed identity authentication. A value of `true` requires that you use managed identity. We recommend this approach over stored authentication credentials as a security best practice.

## AcrUserManagedIdentityID

Indicates the managed identity to use when obtaining the image from an Azure Container Registry instance. Requires that `AcrUseManagedIdentityCreds` is set to `true`. These values are valid:   

| Value | Description |
| ---- | ---- |
| `system` | The system assigned managed identity of the function app is used. |
| `<USER_IDENTITY_RESOURCE_ID>` | The fully qualified resource ID of a user-assigned managed identity. | 

The identity that you specify must be added to the `ACRPull` role in the container registry. For more information, see [Create and configure a function app on Azure with the image](<../../08_Deployment_and_Integration/functions_deploy_container_apps/06_Create_and_configure_a_function_ap.md#create-and-configure-a-function-app-on-azure-with-the-image>).

## alwaysOn

On a function app running in a [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>), the Functions runtime goes idle after a few minutes of inactivity, a which point only requests to an HTTP trigger _wakes up_ your function app. To make sure that your non-HTTP triggered functions run correctly, including Timer trigger functions, enable Always On for the function app by setting the `alwaysOn` site setting to a value of `true`.

## functionsRuntimeAdminIsolationEnabled

Determines whether the built-in administrator (`/admin`) endpoints in your function app can be accessed. When set to `false` (the default), the app allows requests to endpoints under `/admin` when those requests present a [master key](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) in the request. When `true`, `/admin` endpoints can't be accessed, even with a master key.

This property can't be set for apps running on Linux in a Consumption plan.
