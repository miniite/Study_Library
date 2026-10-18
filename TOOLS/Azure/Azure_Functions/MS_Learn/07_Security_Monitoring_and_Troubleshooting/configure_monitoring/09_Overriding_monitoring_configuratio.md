---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/configure_monitoring/09_Overriding_monitoring_configuratio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to configure monitoring for Azure Functions - Overriding monitoring configuration at runtime

[← Solutions with high volume of telemetry](<08_Solutions_with_high_volume_of_tele.md>) · [overview ↑](<_index.md>) · section 9/9 of [How to configure monitoring for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to connect your function app to Application Insights for monitoring and how to configure data collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Finally, there could be situations where you need to quickly change the logging behavior of a certain category in production, and you don't want to make a whole deployment just for a change in the *host.json* file. For such cases, you can override the [host.json values](<../../11_Reference/functions_host_json/10_Override_host_json_values.md#override-hostjson-values>).

To configure these values at App settings level (and avoid redeployment on just *host.json* changes), you should override specific `host.json` values by creating an equivalent value as an application setting. When the runtime finds an application setting in the format `AzureFunctionsJobHost__path__to__setting`, it overrides the equivalent `host.json` setting located at `path.to.setting` in the JSON. When expressed as an application setting, a double underscore (`__`) replaces the dot (`.`) used to indicate JSON hierarchy. For example, you can use the following app settings to configure individual function log levels in `host.json`.

| Host.json path | App setting |
|----------------|-------------|
| logging.logLevel.default  | AzureFunctionsJobHost__logging__logLevel__default  |
| logging.logLevel.Host.Aggregator | AzureFunctionsJobHost__logging__logLevel__Host.Aggregator |
| logging.logLevel.Function | AzureFunctionsJobHost__logging__logLevel__Function |
| logging.logLevel.Function.Function1 | AzureFunctionsJobHost__logging__logLevel__Function.Function1 |
| logging.logLevel.Function.Function1.User | AzureFunctionsJobHost__logging__logLevel__Function.Function1.User |

You can override the settings directly at the Azure portal Function App Configuration pane or by using an Azure CLI or PowerShell script.

**Azure CLI**

```azurecli-interactive
az functionapp config appsettings set --name MyFunctionApp --resource-group MyResourceGroup --settings "AzureFunctionsJobHost__logging__logLevel__Host.Aggregator=Information"
```

**PowerShell**

```powershell
Update-AzFunctionAppSetting -Name MyAppName -ResourceGroupName MyResourceGroupName -AppSetting @{"AzureFunctionsJobHost__logging__logLevel__Host.Aggregator" = "Information"}
```

---

> **Note**
> Overriding the `host.json` through changing app settings will restart your function app.
> App settings that contain a period aren't supported when running on Linux in an Elastic Premium plan or a Dedicated (App Service) plan. In these hosting environments, you should continue to use the *host.json* file.

## Monitor function apps using Health check

You can use the Health Check feature to monitor function apps on the Premium (Elastic Premium) and Dedicated (App Service) plans. Health check isn't an option for the Flex Consumption and Consumption plans. To learn how to configure it, see [Monitor App Service instances using Health check](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/monitor-instances-health-check). Your function app should have an HTTP trigger function that responds with an HTTP status code of 200 on the same endpoint as configured on the `Path` parameter of the health check. You can also have that function perform extra checks to ensure that dependent services are reachable and working.

## Related content

For more information about monitoring, see:

+ [Monitor Azure Functions](<../functions_monitoring/_index.md>)
+ [Analyze Azure Functions telemetry data in Application Insights](<../analyze_telemetry_data/_index.md>)
+ [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)

[host.json]: functions-host-json.md
