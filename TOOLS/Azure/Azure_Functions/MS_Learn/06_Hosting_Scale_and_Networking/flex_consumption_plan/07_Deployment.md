---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/07_Deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Deployment

[← Mount file shares](<06_Mount_file_shares.md>) · [Billing →](<08_Billing.md>) · section 7/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deployments in the Flex Consumption plan follow a single path. You no longer need app settings to influence deployment behavior. You build and zip your project code into an application package, and then deploy it to a blob storage container. On startup, your app gets the package and runs your function code from this package. By default, the same storage account used to store internal host metadata (`AzureWebJobsStorage`) also serves as the deployment container. However, you can use an alternative storage account or choose your preferred authentication method by [configuring your app's deployment settings](<../flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>).

> **Tip**
> The Azure portal provides a **Flex Consumption Deployment** diagnostic tool. Open your Flex Consumption app, select **Diagnose and solve problems**, and search for `Flex Consumption Deployment`. This tool displays detailed information about your deployments, including deployment history, package status, and troubleshooting recommendations.

### Zero-downtime deployments

> **Note**
> Zero-downtime deployments by using rolling updates are currently in public preview.

Flex Consumption provides zero-downtime deployments through rolling updates as the [site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>). This strategy allows you to apply code deployments and configuration changes gradually across instances without interrupting function execution. Other hosting plans use deployment slots to minimize downtime during deployments. For deployment options across all hosting plans, see [optimize deployments](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/03_Optimize_deployments.md#optimize-deployments>).
