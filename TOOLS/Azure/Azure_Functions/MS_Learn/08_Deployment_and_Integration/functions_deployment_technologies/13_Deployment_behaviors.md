---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/13_Deployment_behaviors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behaviors

[← Deployment behavior by hosting plan - Container image deployment](<12_Deployment_behavior_by_hosting_pla.md>) · [overview ↑](<_index.md>) · section 13/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you deploy updates to your function app code, the deployment behavior depends on your hosting plan.

Currently executing functions stop when you deploy new code. After deployment finishes, the new code loads and starts processing requests. This forceful termination behavior is known as a **recreate strategy**. For near zero-downtime deployments, use [deployment slots](#deployment-slots).

Review [Improve the performance and reliability of Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/03_Write_functions_to_be_stateless.md#write-functions-to-be-stateless>) to learn how to write stateless and defensive functions.

The default behavior uses the **recreate strategy**, which stops currently executing functions during deployment. Flex Consumption supports two site update strategies. You can [configure rolling updates](<../flex_consumption_site_updates/_index.md>) for zero-downtime deployments.

Azure Container Apps manages application updates by using revisions. For more information about controlling how new revisions receive traffic, see [Update and deploy changes in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions).

## Deployment slots

Flex Consumption doesn't support deployment slots. For zero-downtime deployments, [configure rolling updates](<../flex_consumption_site_updates/_index.md>).

## Deployment slots

When you deploy your function app to Azure, you can deploy to a separate deployment slot instead of directly to production. Deploying to a deployment slot and then swapping into production after verification is the recommended way to configure [continuous deployment](<../functions_continuous_deployment/_index.md>).

The way that you deploy to a slot depends on the specific deployment tool you use. For example, when you use Azure Functions Core Tools, include the `--slot` option to indicate the name of a specific slot for the [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command.

For more information on deployment slots, see the [Azure Functions Deployment Slots](<../functions_deployment_slots/_index.md>) documentation.

## Next steps

Read these articles to learn more about deploying your function apps:

+ [Continuous deployment for Azure Functions](<../functions_continuous_deployment/_index.md>)
+ [Continuous delivery by using Azure Pipelines](<../functions_how_to_azure_devops.md>)
+ [Zip deployments for Azure Functions](<../deployment_zip_push/_index.md>)
+ [Automate resource deployment for your function app in Azure Functions](<../../04_Languages_and_Development/functions_infrastructure_as_code/_index.md>)
+ [Configure zero-downtime deployments in Flex Consumption](<../flex_consumption_site_updates/_index.md>)
