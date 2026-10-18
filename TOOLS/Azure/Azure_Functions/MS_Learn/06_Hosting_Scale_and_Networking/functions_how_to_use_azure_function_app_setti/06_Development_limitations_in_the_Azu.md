---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your function app - Development limitations in the Azure portal

[← Plan migration](<05_Plan_migration.md>) · [Platform features →](<07_Platform_features.md>) · section 6/7 of [Manage your function app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to configure function app settings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the operating systems and languages that support in-portal editing:

| Language | Flex Consumption | Premium | Dedicated | Consumption | 
|-|:-----------------: |:----------------:|:-----------------:|:-----------------:|
| C# | | | | |
| Java | | | | |
| JavaScript (Node.js) | |✔|✔| Windows-only |
| Python | | Linux-only | Linux-only| Linux-only |
| PowerShell | |Windows-only|Windows-only|Windows-only|
| TypeScript (Node.js) | | | | | 

Consider these limitations when you develop your functions in the [Azure portal](https://portal.azure.com):

+ In-portal editing is supported only for functions that were created or last modified in the Azure portal.
+ In-portal editing is supported only for [JavaScript](<../../04_Languages_and_Development/functions_reference_node/_index.md>), [PowerShell](<../../04_Languages_and_Development/functions_reference_powershell/_index.md>), [Python](<../../04_Languages_and_Development/functions_reference_python/_index.md>), and [C# script](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>) (in-process) functions.
+ In-portal editing isn't currently supported by the [Flex Consumption plan](<../flex_consumption_plan/10_Considerations.md#considerations>).
+ The ability to run your apps on Linux in a Consumption plan is planned for retirement. For more information, see [Azure Functions Consumption plan hosting](<../consumption_plan.md>).
+ When you deploy code to a function app from outside the Azure portal, you can no longer edit any of the code for that function app in the portal. In this case, just continue using [local development](<../../04_Languages_and_Development/functions_develop_local/_index.md>).
+ For Python, development with custom modules isn't currently supported in the portal. To add custom modules to your function app, you must [develop your app locally](<../../04_Languages_and_Development/functions_develop_local/_index.md>).
+ For compiled C# functions and Java functions, you can create the function app and related resources in the portal. However, you must create the functions code project locally and then publish it to Azure.

When possible, develop your functions locally and publish your code project to a function app in Azure. For more information, see [Code and test Azure Functions locally](<../../04_Languages_and_Development/functions_develop_local/_index.md>).
