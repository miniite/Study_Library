---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scale"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosting options

**Learn page, split into 10 sections** · `limits-and-quotas` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare the various options you need to consider when choosing a hosting plan in which to run your function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a function app in Azure, you must choose a hosting option for your app. Azure provides you with these hosting options for your function code:

| Hosting option | Service | Availability | Container support |
| --- | --- | --- | --- | 
| **[Flex Consumption plan]** | Azure Functions | Generally available (GA) |  None | 
| **[Premium plan]** | Azure Functions | GA | Linux |
| **[Dedicated plan]** | Azure Functions | GA | Linux |
| **[Container Apps]** | Azure Container Apps | GA | Linux |
| **[Consumption plan]** (legacy) | Azure Functions | Windows - GA<br/>Linux - Retired | None |

> **Important**
> The Consumption plan is a legacy hosting plan. For new serverless function apps, use the [Flex Consumption plan]. For existing Consumption plan apps, [migrate to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex).

The Azure App Service infrastructure on both Linux and Windows virtual machines facilitates the Azure Functions hosting options. The hosting option you choose dictates the following behaviors:

- How your function app is scaled.
- The resources available to each function app instance.
- Support for advanced functionality, such as Azure Virtual Network connectivity.
- Support for Linux containers.

The plan you choose also impacts the costs for running your function code. For more information, see [Billing](#billing).

This article provides a detailed comparison between the various hosting options. To learn more about running and managing your function code in Linux containers, see [Linux container support in Azure Functions](<../../06_Hosting_Scale_and_Networking/container_concepts/_index.md>).

## Sections (read in order)

1. [Overview of plans](<01_Overview_of_plans.md>)
2. [Operating system support](<02_Operating_system_support.md>)
3. [Function app timeout duration](<03_Function_app_timeout_duration.md>)
4. [Scale](<04_Scale.md>)
5. [Cold start behavior](<05_Cold_start_behavior.md>)
6. [Service limits](<06_Service_limits.md>)
7. [Networking features](<07_Networking_features.md>)
8. [Certificates](<08_Certificates.md>)
9. [Billing](<09_Billing.md>)
10. [Limitations for creating new function apps in an existing resource group](<10_Limitations_for_creating_new_funct.md>)
