---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_best_practices/01_Choose_the_correct_hosting_plan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliable Azure Functions - Choose the correct hosting plan

[← overview](<_index.md>) · [Configure storage correctly →](<02_Configure_storage_correctly.md>) · section 1/7 of [Best practices for reliable Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn best practices for designing, deploying, and maintaining efficient function code running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a function app in Azure, you must choose a hosting plan for your app. The plan you choose affects performance, reliability, and cost. Azure Functions provides the following hosting plans:

- [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
- [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)
- [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>)
- [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>)

When possible, use the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) to host your dynamic scale apps.  

In the context of the App Service platform, the *Premium* plan that dynamically hosts your functions is the Elastic Premium plan (EP). Other Dedicated (App Service) plans are called Premium. For more information, see [Azure Functions Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>).

The hosting plan you choose determines the following behaviors:

- How your function app scales based on demand and how instance allocation is managed.
- The resources available to each function app instance.
- Support for advanced functionality, such as Azure Virtual Network connectivity.

For more information about choosing the correct hosting plan and a detailed comparison between the plans, see [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>).

Choose the correct plan when you create your function app. Functions provides a limited ability to switch your hosting plan, primarily between Consumption and Elastic Premium plans. For more information, see [Plan migration](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/05_Plan_migration.md#plan-migration>).
