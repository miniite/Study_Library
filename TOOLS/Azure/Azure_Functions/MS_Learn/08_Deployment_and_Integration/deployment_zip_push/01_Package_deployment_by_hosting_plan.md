---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/01_Package_deployment_by_hosting_plan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Package deployment by hosting plan

[← overview](<_index.md>) · [Create a deployment package →](<02_Create_a_deployment_package.md>) · section 1/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the deployment process and package configuration for each hosting plan:

| Hosting plan | Deployment process | Package configuration |
| --- | --- | --- |
| Flex Consumption plan | Managed package deployment | Runs from the deployed package by default. Don't set `WEBSITE_RUN_FROM_PACKAGE`. |
| Premium plan | ZIP deployment | Set `WEBSITE_RUN_FROM_PACKAGE` to `1` to run from the deployed package. |
| Dedicated (App Service) plan | ZIP deployment | Set `WEBSITE_RUN_FROM_PACKAGE` to `1` to run from the deployed package. |
| Consumption plan on Windows | ZIP deployment | Set `WEBSITE_RUN_FROM_PACKAGE` to `1` to run from the deployed package. |
| Consumption plan on Linux | Remote build or external package URL | Use an external package URL for a locally built package. |
| Azure Container Apps | Container image deployment | Package-based code deployment doesn't apply. |

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

Function apps hosted on Azure Container Apps are deployed as container images, not .zip packages. To create and deploy an image-based function app, see [Create a function app on Azure Container Apps using code](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-container-apps).
