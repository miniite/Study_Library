---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/dedicated_plan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dedicated hosting plans for Azure Functions

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the benefits of running Azure Functions on a dedicated App Service hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article is about hosting your function app with dedicated resources in an App Service plan, including in an App Service Environment (ASE). For other hosting options, see the [hosting plan article](<../01_Overview_and_Resources/functions_scale/_index.md>).

An App Service plan defines a set of dedicated compute resources for an app to run. These dedicated compute resources are analogous to the [_server farm_](https://wikipedia.org/wiki/Server_farm) in conventional hosting. One or more function apps can be configured to run on the same computing resources (App Service plan) as other App Service apps, such as web apps. The dedicated App Service plans supported for function app hosting include Basic, Standard, Premium, and Isolated SKUs. For details about how the App Service plan works, see the [Azure App Service plans in-depth overview](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-hosting-plans).

> **Important**
> Azure functions doesn't support Free and Shared tier App Service plans. For a lower-cost option hosting your function executions, you should instead consider the [Consumption plan](<consumption_plan.md>) or the [Flex Consumption plan](<flex_consumption_plan/_index.md>), where you're billed based on function executions.  

Consider a dedicated App Service plan in the following situations:

* You have existing, underutilized VMs that are already running other App Service instances.
* You want to provide a custom image on which to run your functions.

## Billing

You pay for function apps in an App Service Plan as you would for other App Service resources. This differs from Azure Functions [Consumption plan](<consumption_plan.md>) or [Premium plan](<functions_premium_plan/_index.md>) hosting, which have consumption-based cost components. You're billed only for the plan, regardless of how many function apps or web apps run in the plan. To learn more, see the [App Service pricing page](https://azure.microsoft.com/pricing/details/app-service/windows/).

## <a name="always-on"></a> Always On

When you run your app on an App Service plan, you should enable the **Always on** setting so that your function app runs correctly. On an App Service plan, the Functions runtime goes idle after a few minutes of inactivity. The **Always on** setting is available only on an App Service plan. In other plans, the platform activates function apps automatically. If you choose not to enable **Always on**, you can reactivate an idled app in these ways:

* Send a request to an HTTP trigger endpoint or any other endpoint on the app. Even a failed request should wake up your app.
* Access your app in the [Azure portal](https://portal.azure.com).

Even with **Always on** enabled, the execution timeout for individual functions is controlled by the `functionTimeout` setting in the [host.json](<../11_Reference/functions_host_json/06_functionTimeout.md#functiontimeout>) project file.

## Scaling

Using an App Service plan, you can manually scale out by adding more VM instances. You can also enable autoscale, though autoscale will be slower than the elastic scale of the Premium plan. For more information, see [Scale instance count manually or automatically](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started?toc=%2fazure%2fapp-service%2ftoc.json). You can also scale up by choosing a different App Service plan. For more information, see [Scale up an app in Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/manage-scale-up).

> **Note**
> When running JavaScript (Node.js) functions on an App Service plan, you should choose a plan that has fewer vCPUs. For more information, see [Choose single-core App Service plans](<../04_Languages_and_Development/functions_reference_node/24_Recommendations.md#choose-single-vcpu-app-service-plans>).

## App Service Environments

Running in an App Service Environment (ASE) lets you fully isolate your functions and take advantage of higher numbers of instances than an App Service Plan. To get started, see [Introduction to the App Service Environments](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/overview).

If you just want to run your function app in a virtual network, you can do this using the [Premium plan](<functions_premium_plan/_index.md>). To learn more, see [Establish Azure Functions private site access](<../03_Tutorials/functions_create_private_site_access/_index.md>).

## Next steps

* [Azure Functions hosting options](<../01_Overview_and_Resources/functions_scale/_index.md>)
* [Azure App Service plan overview](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-hosting-plans)
