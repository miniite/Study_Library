---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_function_app_portal"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function app in the Azure portal

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a function app for serverless execution in Azure Functions using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to use the Azure portal to create a function app that's hosted in Azure Functions. These hosting plan options, which support dynamic, event-driven scaling, are featured:

| Hosting option | Description |
| ----- | ----- |
| [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | Linux-only plan that provides rapid horizontal scaling with support for managed identities, virtual networking, and pay-as-you-go billing. |
| [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | Provides longer execution times, more control over CPU and memory, and support for containers and virtual networks. |
| [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) | Legacy dynamic hosting plan that supports Windows apps. |
| [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | Not covered in this article. See [Create an App Service app in the Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/quickstart-custom-container). |
| [Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-container-apps) | Not covered in this article. See [Create a function app on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-container-apps). |

The Flex Consumption plan is the recommended plan for hosting serverless compute resources in Azure.

Choose your preferred hosting plan at the [top](#top) of the article. For more information about all supported hosting options, see [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>).

## Sections (read in order)

1. [Prerequisites + Create a function app](<01_Prerequisites_Create_a_function_ap.md>)
2. [Next steps](<02_Next_steps.md>)
