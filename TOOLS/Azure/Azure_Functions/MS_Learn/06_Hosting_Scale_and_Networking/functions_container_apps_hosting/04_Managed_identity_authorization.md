---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_container_apps_hosting/04_Managed_identity_authorization"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Container Apps hosting of Azure Functions - Managed identity authorization

[← Deployment options](<03_Deployment_options.md>) · [Event-driven scaling →](<05_Event_driven_scaling.md>) · section 4/7 of [Azure Container Apps hosting of Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about how you can use Azure Functions on Azure Container Apps to host and manage containerized function apps in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For the best security, you should connect to remote services using Microsoft Entra authentication and managed identity authorization. You can use managed identities for these connections:

+ [Default storage account (`AzureWebJobsStorage`)](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>) 
+ [Azure Container Registry](<../../08_Deployment_and_Integration/functions_deploy_container_apps/06_Create_and_configure_a_function_ap.md#create-and-configure-a-function-app-on-azure-with-the-image>)

When running in Container Apps, you can use Microsoft Entra ID with managed identities for all binding extensions that support managed identities. Currently, only these binding extensions support event-driven scaling when using managed identity authentication:

+ Azure Event Hubs
+ Azure Queue Storage
+ Azure Service Bus

For other bindings, use fixed replicas when using managed identity authentication. For more information, see [Manage connections in Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).

## Virtual network integration

When you host your function apps in a Container Apps environment, your functions are able to take advantage of both internally and externally accessible virtual networks. To learn more about environment networks, see [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking).
