---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions

**Learn page, split into 10 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to create a ready-to-run .zip deployment package, deploy the package to Azure, and configure your function app to run directly from the package. You can deploy by using Azure Functions Core Tools, Azure CLI, or the deployment REST APIs.

Package-based deployment is the default for function apps that run from code. The deployment technology and package configuration depend on the hosting plan. Select your hosting plan at the top of this article.

Azure Functions has the full range of continuous deployment and integration options that Azure App Service provides. For more information, see [Continuous deployment for Azure Functions](<../functions_continuous_deployment/_index.md>).

## Sections (read in order)

1. [Package deployment by hosting plan](<01_Package_deployment_by_hosting_plan.md>)
2. [Create a deployment package](<02_Create_a_deployment_package.md>)
3. [Deploy a package](<03_Deploy_a_package.md>)
4. [Deploy a package](<04_Deploy_a_package.md>)
5. [Deploy ZIP file with REST APIs](<05_Deploy_ZIP_file_with_REST_APIs.md>)
6. [Deploy by using an Azure Resource Manager template](<06_Deploy_by_using_an_Azure_Resource.md>)
7. [Run functions from the deployment package](<07_Run_functions_from_the_deployment.md>)
8. [Deployment customization](<08_Deployment_customization.md>)
9. [Download your function app files](<09_Download_your_function_app_files.md>)
10. [Download your function app files](<10_Download_your_function_app_files.md>)
