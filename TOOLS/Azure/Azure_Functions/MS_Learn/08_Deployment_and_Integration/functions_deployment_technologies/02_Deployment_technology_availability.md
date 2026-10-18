---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/02_Deployment_technology_availability"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment technology availability

[← Deployment methods](<01_Deployment_methods.md>) · [Key concepts →](<03_Key_concepts.md>) · section 2/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The deployment method also depends on the hosting plan and operating system on which you run your function app.  

Currently, Functions offers five options for hosting your function apps:

+ [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
+ [Elastic Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)
+ [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>)
+ [Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview)
+ [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) (legacy)

Each plan has different behaviors. Not all deployment technologies are available for each hosting plan and operating system. This chart provides information on the supported deployment technologies:

| Deployment technology | Flex Consumption | Consumption | Elastic Premium | Dedicated | Container Apps |
| --- | :---: | :---: | :---: | :---: | :---: |
| Flex Consumption package deployment | Supported | Not supported | Not supported | Not supported | Not supported |
| ZIP deployment | Not supported | Supported | Supported | Supported | Not supported |
| External package URL<sup>1</sup> | Not supported | Supported | Supported | Supported | Not supported |
| Container image (Docker) | Not supported | Linux-only | Linux-only | Linux-only | Supported |
| Source control | Not supported | Windows-only | Supported | Supported | Not supported |
| Local Git<sup>1</sup> | Not supported | Windows-only | Supported | Supported | Not supported |
| FTPS<sup>1</sup> | Not supported | Windows-only | Supported | Supported | Not supported |
| In-portal editing<sup>2</sup> | Not supported | Supported | Supported | Supported | Not supported |

1. Deployment technologies that require you to manually sync triggers aren't recommended.
2. In-portal editing is disabled when code is deployed to your function app from outside the portal. For more information, including language support details for in-portal editing, see [Language support details](<../../04_Languages_and_Development/supported_languages/03_Language_support_details.md#language-support-details>).

Select your hosting plan at the top of this article to view the deployment technologies and behaviors that apply to your function app.
