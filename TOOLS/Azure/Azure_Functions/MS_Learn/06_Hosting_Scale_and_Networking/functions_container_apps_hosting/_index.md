---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_container_apps_hosting"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Container Apps hosting of Azure Functions

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how you can use Azure Functions on Azure Container Apps to host and manage containerized function apps in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> You can host Azure Functions directly in Azure Container Apps by using the `Microsoft.App` resource provider. By using this integration, you can use all the features and capabilities of Azure Container Apps and benefit from the Functions programming model and event-driven autoscaling.
>
> Use this approach for most containerized workloads. For more information, see [Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview).

This article documents the legacy approach that uses the `Microsoft.Web` resource provider to deploy containerized function apps to a Container Apps environment.

Azure Functions provides integrated support for developing, deploying, and managing containerized function apps on [Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/overview). Use Azure Container Apps to host your function app containers when you need to run your event-driven functions in Azure in the same environment as other microservices, APIs, websites, workflows, or any container-hosted programs. Container Apps hosting lets you run your functions in a fully managed, Kubernetes-based environment with built-in support for open-source monitoring, mTLS, Dapr, and Kubernetes Event-driven Autoscaling (KEDA).

You can write your function code in any [language stack supported by Functions](<../../04_Languages_and_Development/supported_languages/_index.md>). You can use the same Functions triggers and bindings with event-driven scaling. You can also use existing Functions client tools and the Azure portal to create containers, deploy function app containers to Container Apps, and configure continuous deployment. 

Container Apps integration also means that network and observability configurations, which are defined at the Container App environment level, apply to your function app as they do to all microservices running in a Container Apps environment. You also get the other cloud-native capabilities of Container Apps, including KEDA, Dapr, Envoy. You can still use Application Insights to monitor your functions executions, and your function app can access the same virtual networking resources provided by the environment.

For a general overview of container hosting options for Azure Functions, see [Linux container support in Azure Functions](<../container_concepts/_index.md>).

## Sections (read in order)

1. [Hosting and workload profiles](<01_Hosting_and_workload_profiles.md>)
2. [Functions in containers](<02_Functions_in_containers.md>)
3. [Deployment options](<03_Deployment_options.md>)
4. [Managed identity authorization](<04_Managed_identity_authorization.md>)
5. [Event-driven scaling](<05_Event_driven_scaling.md>)
6. [Managed resource groups](<06_Managed_resource_groups.md>)
7. [Considerations for Container Apps hosting](<07_Considerations_for_Container_Apps.md>)
