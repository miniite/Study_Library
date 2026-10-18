---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/configure_monitoring/07_Enable_Application_Insights_integr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to configure monitoring for Azure Functions - Enable Application Insights integration

[← Configure scale controller logs](<06_Configure_scale_controller_logs.md>) · [Solutions with high volume of telemetry →](<08_Solutions_with_high_volume_of_tele.md>) · section 7/9 of [How to configure monitoring for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how to connect your function app to Application Insights for monitoring and how to configure data collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a function app to send data to Application Insights, it needs to connect to the Application Insights resource using **only one** of these application settings:

| Setting name | Description |
| ---- | ---- |
| **[`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)** | This setting is recommended and is required when your Application Insights instance runs in a sovereign cloud. The connection string supports other [new capabilities](https://learn.microsoft.com/en-us/azure/azure-monitor/app/migrate-from-instrumentation-keys-to-connection-strings#new-capabilities).   |
| **[`APPINSIGHTS_INSTRUMENTATIONKEY`](<../../11_Reference/functions_app_settings/_index.md>)** | Legacy setting, which Application Insights has deprecated in favor of the connection string setting. |

When you create your function app in the [Azure portal](<../../01_Overview_and_Resources/functions_get_started.md>) from the command line by using [Azure Functions Core Tools](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>) or [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>), Application Insights integration is enabled by default. The Application Insights resource has the same name as your function app, and is created either in the same region or in the nearest region.

### Require Microsoft Entra authentication 

You can use the [`APPLICATIONINSIGHTS_AUTHENTICATION_STRING`](<../../11_Reference/functions_app_settings/_index.md>) setting to enable connections to Application Insights using Microsoft Entra authentication. This creates a consistent authentication experience across all Application Insights pipelines, including Profiler and Snapshot Debugger, as well as from the Functions host and language-specific agents.  

>**Note**
>There's currently no Microsoft Entra ID authentication support for local development.
>
>When ingesting data in a sovereign cloud, Microsoft Entra ID authentication isn't available when using the Application Insights SDK.  OpenTelemetry-based data collection supports Microsoft Entra ID authentication across all cloud environments, including sovereign clouds.

The value contains either `Authorization=AAD` for a system-assigned managed identity or `ClientId=<YOUR_CLIENT_ID>;Authorization=AAD` for a user-assigned managed identity. The managed identity must already be available to the function app, with an assigned role equivalent to [Monitoring Metrics Publisher](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/monitor#monitoring-metrics-publisher). For more information, see [Microsoft Entra authentication for Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/azure-ad-authentication).

The [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>) setting is still required.

> **Note**
> When using `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` to connect to Application Insights using Microsoft Entra authentication, you should also [Disable local authentication for Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/azure-ad-authentication#disable-local-authentication). This configuration requires Microsoft Entra authentication in order for telemetry to be ingested into your workspace.

### New function app in the portal

To review the Application Insights resource being created, select it to expand the **Application Insights** window. You can change the **New resource name** or select a different **Location** in an [Azure geography](https://azure.microsoft.com/global-infrastructure/geographies/) where you want to store your data.

![Screenshot that shows how to enable Application Insights while creating a function app.](<../../_media/enable_ai_new_function_app_b6d9b3.png>)

When you select **Create**, an Application Insights resource is created with your function app, which has the `APPLICATIONINSIGHTS_CONNECTION_STRING` set in application settings. Everything is ready to go.

<a id="manually-connect-an-app-insights-resource"></a>
### Add to an existing function app

If an Application Insights resource wasn't created with your function app, use the following steps to create the resource. You can then add the connection string from that resource as an [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) in your function app.

1. In the [Azure portal](https://portal.azure.com), search for and select **function app**, and then select your function app.

1. Select the **Application Insights is not configured** banner at the top of the window. If you don't see this banner, then your app might already have Application Insights enabled.

   ![Screenshot that shows how to enable Application Insights from the portal.](<../../_media/enable_application_insights_aed24f.png>)

1. Expand **Change your resource** and create an Application Insights resource by using the settings specified in the following table:  

    | Setting      | Suggested value  | Description                                        |
    | ------------ |  ------- | -------------------------------------------------- |
    | **New resource name** | Unique app name | It's easiest to use the same name as your function app, which must be unique in your subscription. |
    | **Location** | West Europe | If possible, use the same [region](https://azure.microsoft.com/regions/) as your function app, or the one that's close to that region. |

    ![Screenshot that shows how to create an Application Insights resource.](<../../_media/ai_general_1b8230.png>)

1. Select **Apply**.

   The Application Insights resource is created in the same resource group and subscription as your function app. After the resource is created, close the **Application Insights** window.

1. In your function app, expand **Settings**, and then select **Environment variables**. In the **App settings** tab, if you see an app setting named `APPLICATIONINSIGHTS_CONNECTION_STRING`, Application Insights integration is enabled for your function app running in Azure. If this setting doesn't exist, add it by using your Application Insights connection string as the value.

> **Note**
> Older function apps might use `APPINSIGHTS_INSTRUMENTATIONKEY` instead of `APPLICATIONINSIGHTS_CONNECTION_STRING`. When possible, update your app to use the connection string instead of the instrumentation key.
