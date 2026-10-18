---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions

**Learn page, split into 17 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To automate deploying your function app, use a Bicep file or an Azure Resource Manager template (ARM template). During deployment, you can use existing Azure resources or create new ones.  

By using deployment automation, both infrastructure as code (IaC) and continuous integration and deployment (CI/CD), you can bring these benefits to your production apps:

+ **Consistency**: Define your infrastructure in code to ensure consistent deployments across environments.
+ **Version Control**: Track changes to your infrastructure and application configurations in source control, along with your project code.
+ **Automation**: Automate deployment, which reduces manual errors and shortens the release process.
+ **Scalability**: Easily replicate infrastructure for multiple environments, such as development, testing, and production.
+ **Disaster Recovery**: Quickly recreate infrastructure after failures or during migrations.

This article shows you how to automate the creation of Azure resources and deployment configurations for Azure Functions. To learn more about continuous deployment of your project code, see [Continuous deployment for Azure Functions](<../../08_Deployment_and_Integration/functions_continuous_deployment/_index.md>). 

The template code to create the required Azure resources depends on the desired hosting options for your function app. This article supports the following hosting options:

| Hosting option | Deployment type | Sample templates |
| ----- | ----- | ----- |
| [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | Code-only | [Bicep](https://github.com/Azure/azure-quickstart-templates/blob/master/quickstarts/microsoft.web/function-app-flex-managed-identities/main.bicep)<br/>[ARM template](https://github.com/Azure/azure-quickstart-templates/blob/master/quickstarts/microsoft.web/function-app-flex-managed-identities/azuredeploy.json)<br/>[Terraform](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/tree/main/IaC/terraformazurerm) |
| [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | Code \| Container | [Bicep](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-premium-plan/main.bicep)<br/>[ARM template](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-premium-plan/azuredeploy.json) |
| [Dedicated plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | Code \| Container | [Bicep](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-dedicated-plan/main.bicep)<br/>[ARM template](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-dedicated-plan/azuredeploy.json) |
| [Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview) | Container-only | [Bicep](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/ACAKindfunctionapp)|
| [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>)(legacy) | Code-only | [Bicep](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-windows-consumption/main.bicep)<br/>[ARM template](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-windows-consumption/azuredeploy.json) |

For new serverless function apps, use the Flex Consumption plan. <br/>The Consumption plan is a legacy hosting plan. For existing apps, [migrate to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex).

Make sure to select your hosting plan at the top of the article.
> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

When using this article, keep these considerations in mind:

+ There's no canonical way to structure an ARM template.
 
+ You can modularize a Bicep deployment into multiple Bicep files and [Azure Verified Modules (AVMs)](https://azure.github.io/Azure-Verified-Modules/overview/introduction/). 

+ This article assumes that you have a basic understanding of [creating Bicep files](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/bicep/file) or [authoring Azure Resource Manager templates](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/templates/syntax). 
+ Examples are shown as individual sections for specific resources. For a broad set of complete Bicep file and ARM template examples, see [these function app deployment examples](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&terms=%22azure%20functions%22&products=azure-resource-manager). 
+ Examples are shown as individual sections for specific resources. For Bicep, [Azure Verified Modules (AVM)](https://azure.github.io/Azure-Verified-Modules/) are shown, when available. For a broad set of complete Bicep file and ARM template examples, see [these Flex Consumption app deployment examples](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&terms=%22azure%20functions%20flex%22&products=azure-resource-manager). 
+ Examples are shown as individual sections for specific resources.

## Sections (read in order)

1. [Required resources](<01_Required_resources.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create storage account](<03_Create_storage_account.md>)
4. [Create Application Insights](<04_Create_Application_Insights.md>)
5. [Create the hosting plan](<05_Create_the_hosting_plan.md>)
6. [Create the function app](<06_Create_the_function_app.md>)
7. [Deployment sources](<07_Deployment_sources.md>)
8. [Zip deployment package](<08_Zip_deployment_package.md>)
9. [Remote builds](<09_Remote_builds.md>)
10. [Linux containers](<10_Linux_containers.md>)
11. [Application configuration](<11_Application_configuration.md>)
12. [Slot deployments](<12_Slot_deployments.md>)
13. [Secured deployments](<13_Secured_deployments.md>)
14. [Function access keys](<14_Function_access_keys.md>)
15. [Create your template](<15_Create_your_template.md>)
16. [Validate your template](<16_Validate_your_template.md>)
17. [Deploy your template](<17_Deploy_your_template.md>)
