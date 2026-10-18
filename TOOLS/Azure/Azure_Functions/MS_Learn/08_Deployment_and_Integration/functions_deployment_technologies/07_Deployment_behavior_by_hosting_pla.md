---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/07_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - Docker container

[← Deployment behavior by hosting plan - External package URL](<06_Deployment_behavior_by_hosting_pla.md>) · [Deployment behavior by hosting plan - Source control →](<08_Deployment_behavior_by_hosting_pla.md>) · section 7/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can deploy a function app running in a Linux container.

>**How to use it:** [Create your functions in a Linux container](<../functions_create_container_registry/_index.md>) then deploy the container to a Premium or Dedicated plan in Azure Functions or another container host. Use the [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) to create a customized Dockerfile for your project that you use to build a containerized function app. You can use the container in the following deployments:
>
>+ Deploy to Azure Functions resources you create in the Azure portal. For more information, see [Azure portal create using containers](<../functions_how_to_custom_container/_index.md>). 
>+ Deploy to Azure Functions resources you create from the command line. Requires either a Premium or Dedicated (App Service) plan. To learn how, see [Create your first containerized Azure Functions](<../../04_Languages_and_Development/functions_deploy_container/_index.md>). 
>+ Deploy to a Kubernetes cluster. You can deploy to a cluster using [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>). Use the [`func kubernetes deploy`](<../../11_Reference/functions_core_tools_reference/21_func_kubernetes_deploy.md#func-kubernetes-deploy>) command. 

>**When to use it:** Use the Docker container option when you need more control over the Linux environment where your function app runs and where the container is hosted. This deployment mechanism is available only for functions running on Linux.

>**Where app content is stored:** You store app content in the specified container registry as a part of the image.
