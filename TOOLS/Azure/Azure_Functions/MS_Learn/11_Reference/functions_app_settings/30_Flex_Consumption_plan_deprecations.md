---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/30_Flex_Consumption_plan_deprecations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - Flex Consumption plan deprecations

[← vnetContentShareEnabled](<29_vnetContentShareEnabled.md>) · [overview ↑](<_index.md>) · section 30/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), these site properties and application settings are deprecated and shouldn't be used when creating function app resources:

| Setting/property | Reason | 
| ----- | ----- | 
| `ENABLE_ORYX_BUILD` |Replaced by the `remoteBuild` parameter when deploying in Flex Consumption|
| `FUNCTIONS_EXTENSION_VERSION` | App setting is managed by the platform and shouldn't be set manually. |
| `FUNCTIONS_WORKER_RUNTIME` |Replaced by `name` in `properties.functionAppConfig.runtime`|
| `FUNCTIONS_WORKER_RUNTIME_VERSION` |Replaced by `version` in `properties.functionAppConfig.runtime`|
| `FUNCTIONS_MAX_HTTP_CONCURRENCY` |Replaced by scale and concurrency's trigger section|
| `FUNCTIONS_WORKER_PROCESS_COUNT` |Setting not valid|
| `FUNCTIONS_WORKER_DYNAMIC_CONCURRENCY_ENABLED` |Setting not valid|
| `SCM_DO_BUILD_DURING_DEPLOYMENT`|Replaced by the `remoteBuild` parameter when deploying in Flex Consumption|
| `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` |Replaced by functionAppConfig's deployment section|
| `WEBSITE_CONTENTOVERVNET` |Not used for networking in Flex Consumption|
| `WEBSITE_CONTENTSHARE` |Replaced by functionAppConfig's deployment section|
| `WEBSITE_DNS_SERVER` |DNS is inherited from the integrated virtual network in Flex|
| `WEBSITE_MAX_DYNAMIC_APPLICATION_SCALE_OUT` |Replaced by `maximumInstanceCount` in `properties.functionAppConfig.scaleAndConcurrency`|
| `WEBSITE_NODE_DEFAULT_VERSION` |Replaced by `version` in `properties.functionAppConfig.runtime`|
| `WEBSITE_RUN_FROM_PACKAGE`|Not used for deployments in Flex Consumption|
| `WEBSITE_SKIP_CONTENTSHARE_VALIDATION` |Content share isn't used in Flex Consumption|
| `WEBSITE_VNET_ROUTE_ALL` |Not used for networking in Flex Consumption|
| `properties.alwaysOn` |Not valid|
| `properties.containerSize` |Renamed as `instanceMemoryMB`|
| 'properties.dnsConfiguration.dnsServers'| DNS is inherited from the integrated virtual network in a Flex Consumption plan. |
| `properties.ftpsState` | FTPS not supported | 
| `properties.isReserved` |Not valid|
| `properties.IsXenon` |Not valid|
| `properties.javaVersion` | Replaced by `version` in `properties.functionAppConfig.runtime`|
| `properties.LinuxFxVersion` |Replaced by `properties.functionAppConfig.runtime`|
| `properties.netFrameworkVersion` |Replaced by `version` in `properties.functionAppConfig.runtime`|
| `properties.powerShellVersion` |Replaced by `version` in `properties.functionAppConfig.runtime`|
| `properties.siteConfig.functionAppScaleLimit` |Renamed as `maximumInstanceCount`|
| `properties.siteConfig.preWarmedInstanceCount` | Renamed as `alwaysReadyInstances` |
| `properties.use32BitWorkerProcess` |32-bit not supported |
| `properties.vnetBackupRestoreEnabled` |Not used for networking in Flex Consumption|
| `properties.vnetContentShareEnabled` |Not used for networking in Flex Consumption|
| `properties.vnetImagePullEnabled` |Not used for networking in Flex Consumption|
| `properties.vnetRouteAllEnabled` |Not used for networking in Flex Consumption|
| `properties.windowsFxVersion` |Not valid|

## Related content

- [Learn how to update app settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>)
- [See configuration settings in the host.json file](<../functions_host_json/_index.md>)
- [See other app settings for App Service apps](https://github.com/projectkudu/kudu/wiki/Configurable-settings)
