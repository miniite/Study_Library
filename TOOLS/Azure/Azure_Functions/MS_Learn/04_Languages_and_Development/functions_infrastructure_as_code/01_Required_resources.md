---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/01_Required_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Required resources

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must create or configure these resources for an Azure Functions-hosted deployment:

| Resource  | Requirement | Syntax and properties reference |
|------|-------|----|
| A [storage account](#create-storage-account) | Required | [Microsoft.Storage/storageAccounts](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts) |
| An [Application Insights](#create-application-insights) component | Recommended | [Microsoft.Insights/components](https://learn.microsoft.com/en-us/azure/templates/microsoft.insights/components)<sup>*</sup>|  
| A [hosting plan](#create-the-hosting-plan)| Required | [Microsoft.Web/serverfarms](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/serverfarms) |
| A [function app](#create-the-function-app) | Required | [Microsoft.Web/sites](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites)  |
You must create or configure these resources for an Azure Functions-hosted deployment:
 
| Resource  | Requirement | Syntax and properties reference |
|------|-------|----|
| A [storage account](#create-storage-account) | Required | [Microsoft.Storage/storageAccounts](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts) |
| An [Application Insights](#create-application-insights) component | Recommended | [Microsoft.Insights/components](https://learn.microsoft.com/en-us/azure/templates/microsoft.insights/components)<sup>*</sup>|  
| A [function app](#create-the-function-app) | Required | [Microsoft.Web/sites](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites)  |
An Azure Container Apps-hosted deployment typically consists of these resources:

| Resource  | Requirement | Syntax and properties reference |
|------|-------|----|
| A [storage account](#create-storage-account) | Required | [Microsoft.Storage/storageAccounts](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts) |
| An [Application Insights](#create-application-insights) component | Recommended | [Microsoft.Insights/components](https://learn.microsoft.com/en-us/azure/templates/microsoft.insights/components)<sup>*</sup>|  
| A [managed environment](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview) | Required | [Microsoft.App/managedEnvironments](https://learn.microsoft.com/en-us/azure/templates/microsoft.app/managedenvironments) |
| A [function app](#create-the-function-app) | Required | [Microsoft.Web/sites](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites)  |
<sup>*</sup>If you don't already have a Log Analytics Workspace that your Application Insights instance can use, you also need to create this resource.   

When you deploy multiple resources in a single Bicep file or ARM template, the order in which resources are created is important. This requirement results from dependencies between resources. For such dependencies, make sure to use the `dependsOn` element to define the dependency in the dependent resource. For more information, see either [Define the order for deploying resources in ARM templates](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/templates/resource-dependency) or [Resource dependencies in Bicep](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/bicep/resource-dependencies).
