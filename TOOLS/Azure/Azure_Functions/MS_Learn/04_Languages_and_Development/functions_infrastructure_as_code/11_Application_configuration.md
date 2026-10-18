---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/11_Application_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Application configuration

[← Linux containers](<10_Linux_containers.md>) · [Slot deployments →](<12_Slot_deployments.md>) · section 11/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a Flex Consumption plan, you configure your function app in Azure with two types of properties: 

| Configuration | `Microsoft.Web/sites` property |  
| ---- | ---- |
| Application configuration | `functionAppConfig` |
| Application settings | `siteConfig.appSettings` collection |

You maintain these application configurations in `functionAppConfig`:

| Behavior | Setting in `functionAppConfig`| 
| --- | --- |
| [Always ready instances](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/04_Always_ready_instances.md#always-ready-instances>) |  `scaleAndConcurrency.alwaysReady`  |
| [Deployment source](#deployment-sources) | `deployment` |
| [Instance size](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/02_Instance_sizes.md#instance-sizes>) | `scaleAndConcurrency.instanceMemoryMB` |
| [HTTP trigger concurrency](<../../05_Triggers_and_Bindings/functions_concurrency/03_HTTP_trigger_concurrency.md#http-trigger-concurrency>) | `scaleAndConcurrency.triggers.http.perInstanceConcurrency` |
| [Language runtime](<../../11_Reference/functions_app_settings/_index.md>) | `runtime.name` |
| [Language version](<../supported_languages/_index.md>) | `runtime.version` |
| [Maximum instance count](<../../05_Triggers_and_Bindings/event_driven_scaling/04_Limit_scale_out.md#limit-scale-out>) | `scaleAndConcurrency.maximumInstanceCount` |
| [Site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>) | `siteUpdateStrategy.type` |

The Flex Consumption plan also supports these application settings:

+ Connection string-based settings:
    + [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
    + [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ Managed identity-based settings:
    + [`APPLICATIONINSIGHTS_AUTHENTICATION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
    + [`AzureWebJobsStorage__accountName`](<../../11_Reference/functions_app_settings/_index.md>)

Functions provides the following options for configuring your function app in Azure: 

| Configuration | `Microsoft.Web/sites` property |  
| ---- | ---- |
| Site settings | `siteConfig` |
| Application settings | `siteConfig.appSettings` collection |

These site settings are required on the `siteConfig` property: 
**Windows**

+ [`alwaysOn`](<../../11_Reference/functions_app_settings/27_WEBSITE_TIME_ZONE.md#alwayson>)
+ [`netFrameworkVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#netframeworkversion>)

**Linux**

+ [`alwaysOn`](<../../11_Reference/functions_app_settings/27_WEBSITE_TIME_ZONE.md#alwayson>)
+ [`linuxFxVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>)
+ [`netFrameworkVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#netframeworkversion>)

---  

**Windows**

+ [`netFrameworkVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#netframeworkversion>)  

**Linux**

+ [`linuxFxVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>)
+ [`netFrameworkVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#netframeworkversion>) (C#/PowerShell-only)

---  

+ [`linuxFxVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>)
These site settings are required only when using managed identities to get the image from an Azure Container Registry instance:

+ [`AcrUseManagedIdentityCreds`](<../../11_Reference/functions_app_settings/27_WEBSITE_TIME_ZONE.md#acrusemanagedidentitycreds>)
+ [`AcrUserManagedIdentityID`](<../../11_Reference/functions_app_settings/27_WEBSITE_TIME_ZONE.md#acrusermanagedidentityid>)
These application settings are required (or recommended) for a specific operating system and hosting option:

**Windows**

+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) (recommended)
+ [`WEBSITE_NODE_DEFAULT_VERSION`](<../../11_Reference/functions_app_settings/_index.md>) (Node.js-only)

**Linux**

+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>) 
+ [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>)
 
**Windows**

+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) (recommended)
+ [`WEBSITE_NODE_DEFAULT_VERSION`](<../../11_Reference/functions_app_settings/_index.md>) (Node.js-only)

**Linux**

+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>) 
+ [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) (recommended)

These settings are only required when deploying from a private container registry:

+ [`DOCKER_REGISTRY_SERVER_URL`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers) 
+ [`DOCKER_REGISTRY_SERVER_USERNAME`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers) 
+ [`DOCKER_REGISTRY_SERVER_PASSWORD`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers)
**Windows**

+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) (recommended)
+ [`WEBSITE_NODE_DEFAULT_VERSION`](<../../11_Reference/functions_app_settings/_index.md>) (Node.js-only)

**Linux**

+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>) 
+ [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) (recommended)
 
These settings are only required when deploying from a private container registry:

+ [`DOCKER_REGISTRY_SERVER_URL`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers) 
+ [`DOCKER_REGISTRY_SERVER_USERNAME`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers) 
+ [`DOCKER_REGISTRY_SERVER_PASSWORD`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers)

--- 

These application settings are required for container deployments:
 
+ [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
+ [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>)
 
These settings are only required when deploying from a private container registry:

+ [`DOCKER_REGISTRY_SERVER_URL`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers) 
+ [`DOCKER_REGISTRY_SERVER_USERNAME`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers) 
+ [`DOCKER_REGISTRY_SERVER_PASSWORD`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/reference-app-settings#custom-containers)

Keep these considerations in mind when working with site and application settings using Bicep files or ARM templates:
+ The optional `alwaysReady` setting contains an array of one or more `{name,instanceCount}` objects, with one for each [per-function scale group](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/03_Per_function_scaling.md#per-function-scaling>). These scale groups make always-ready scale decisions. This example sets always-ready counts for both the `http` group and a single function named `helloworld`, which is of a nongrouped trigger type:
	### [Bicep](#tab/bicep)
	```bicep
	alwaysReady: [
	  {
	    name: 'http'
	    instanceCount: 2
	  }
	  {
	    name: 'function:helloworld'
	    instanceCount: 1
	  }
	]
 	```
	### [ARM template](#tab/json)
	```json
	  "alwaysReady": [
	    {
	      "name": "http",
	      "instanceCount": 2
	    },
	    {
	      "name": "function:helloworld",
	      "instanceCount": 1
	    }
	  ]
 	```
+ Consider when to set `WEBSITE_CONTENTSHARE` in an automated deployment. For detailed guidance, see the [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>) reference. 
+ For container deployments, also set [`WEBSITES_ENABLE_APP_SERVICE_STORAGE`](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings#custom-containers) to `false`, since your app content is provided in the container itself. 
+ Always define your application settings as a `siteConfig/appSettings` collection of the `Microsoft.Web/sites` resource you're creating, as shown in the examples in this article. This definition guarantees the settings your function app needs to run are available on initial startup.

+ When adding or updating application settings by using templates, make sure that you include all existing settings with the update. You must do this because the underlying update REST API calls replace the entire `/config/appsettings` resource. If you remove the existing settings, your function app won't run. To programmatically update individual application settings, you can instead use the Azure CLI, Azure PowerShell, or the Azure portal to make these changes. For more information, see [Work with application settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>).

+ When possible, use managed identity-based connections to other Azure services, including the `AzureWebJobsStorage` connection. For more information, see [Configure an identity-based connection](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).
