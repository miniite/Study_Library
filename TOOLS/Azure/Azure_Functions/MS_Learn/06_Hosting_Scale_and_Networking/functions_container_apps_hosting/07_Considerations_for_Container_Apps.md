---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_container_apps_hosting/07_Considerations_for_Container_Apps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Container Apps hosting of Azure Functions - Considerations for Container Apps hosting

[← Managed resource groups](<06_Managed_resource_groups.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Container Apps hosting of Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about how you can use Azure Functions on Azure Container Apps to host and manage containerized function apps in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Keep in mind the following considerations when deploying your function app containers to Container Apps:
 
+ These limitations apply to Kafka triggers:
    + The protocol value of `ssl` isn't supported when hosted on Container Apps. Use a [different protocol value](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/02_Attributes.md#attributes>). 
    + For a Kafka trigger to dynamically scale when connected to Event Hubs, the `username` property must resolve to an application setting that contains the actual username value. When the default `$ConnectionString` value is used, the Kafka trigger isn't able to cause the app to scale dynamically.  
+ For the built-in Container Apps [policy definitions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/policy-reference#policy-definitions), currently only environment-level policies apply to Azure Functions containers.
+ By default, a containerized function app monitors port 80 for incoming requests. If your app must use a different port, use the [`WEBSITES_PORT` application setting](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings#custom-containers) to change this default port.  
+ You aren't currently able to use built-in continuous deployment features when hosting on Container Apps. You must instead deploy from source code using either [Azure Pipelines](<../../08_Deployment_and_Integration/functions_how_to_azure_devops.md#deploy-a-container>) or [GitHub Actions](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/GitHubActions).
+ You currently can't move a Container Apps hosted function app deployment between resource groups or between subscriptions. Instead, you would have to recreate the existing containerized app deployment in a new resource group, subscription, or region. 
+ When using Container Apps, you don't have direct access to the lower-level Kubernetes APIs. 
+ The `containerapp` extension conflicts with the `appservice-kube` extension in Azure CLI. If you have previously published apps to Azure Arc, run `az extension list` and make sure that `appservice-kube` isn't installed. If it is, you can remove it by running `az extension remove -n appservice-kube`.

## Related articles

+ [Hosting and scale](<../../01_Overview_and_Resources/functions_scale/_index.md>)
+ [Create your first containerized functions on Container Apps](<../../08_Deployment_and_Integration/functions_deploy_container_apps/_index.md>)
+ [Native Azure Functions Support in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview)
+ [Create your Native Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-usage)
