---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/container_concepts/01_Container_hosting_options"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linux container support in Azure Functions - Container hosting options

[← overview](<_index.md>) · [Feature support comparison →](<02_Feature_support_comparison.md>) · section 1/3 of [Linux container support in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Describes the options for and benefits of running your function code in Linux containers in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Tip**
> For most containerized workloads, host your function apps in Azure Container Apps. Container Apps provides a fully managed, serverless Kubernetes-based environment with built-in event-driven scaling, scale-to-zero, and GPU support. To get started, see [Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview).

You have several options for hosting your containerized function apps in Azure:

| Hosting option | Benefits |
| --- | --- |  
| **[Azure Container Apps][Azure Container Apps v2] (Recommended)** | Azure Container Apps hosts and manages your function app containers natively by using the `Microsoft.App` resource provider. Run your functions in a fully managed, serverless Kubernetes-based environment with built-in support for open-source monitoring, mTLS, Dapr, and KEDA. Supports scale-to-zero, serverless pay-for-what-you-use billing, dedicated hardware, and GPUs via workload profiles. You benefit from the same Functions programming model and triggers while gaining the full feature set of Container Apps. _Recommended hosting option for containerized function apps in Azure._ |
| **[Azure Container Apps][Azure Container Apps] (legacy)** | Azure Functions provides integrated support for deploying containerized function apps to a [Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/overview) environment by using the `Microsoft.Web` resource provider. While currently supported, this option is planned for future deprecation. For new workloads, use the recommended Container Apps hosting option instead. |
| **[Azure Functions]** | You can host your containerized function apps in Azure Functions by running the container in an [Elastic Premium](<../functions_premium_plan/_index.md>) or an [App Service (Dedicated)](<../dedicated_plan.md>) plan. Premium plan hosting provides you with the benefits of dynamic scaling. You might want to use Dedicated plan hosting to take advantage of existing unused App Service plan resources. |  
| **[Kubernetes]** | Because the Azure Functions runtime provides flexibility in hosting where and how you want, you can host and manage your function app containers directly in Kubernetes clusters. [KEDA](https://keda.sh) (Kubernetes-based Event Driven Autoscaling) pairs seamlessly with the Azure Functions runtime and tooling to provide event driven scale in Kubernetes. **Important:** Kubernetes hosting of your containerized function apps, either by using KEDA or by direct deployment, is an open-source effort that you can use free of cost. _Best-effort_ support for this hosting scenario is provided only by contributors and by the community. You're responsible for maintaining your own function app containers in a cluster, even when deploying them to Azure Kubernetes Service (AKS). |
