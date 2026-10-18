---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/11_Work_with_app_settings_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Work with app settings locally

[← Run functions](<10_Run_functions.md>) · [Application settings in Azure →](<12_Application_settings_in_Azure.md>) · section 11/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When your function app runs in Azure, settings required by your functions are [stored encrypted in app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#settings). During local development, these settings are instead added to the `Values` collection in the *local.settings.json* file. The *local.settings.json* file also stores settings used by local development tools. 

Items in the `Values` collection in your project's *local.settings.json* file are intended to mirror items in your function app's [application settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#settings) in Azure.

By default, these settings aren't migrated automatically when you publish the project to Azure. After publishing finishes, you can choose to publish settings from local.settings.json to your function app in Azure. To learn more, see  [Publish application settings](#publish-application-settings).

Values in **ConnectionStrings** are never published.

**Isolated process**
Your code can read the function application settings values as environment variables. For more information, see [Environment variables](<../functions_dotnet_class_library/13_Environment_variables.md#environment-variables>).

**In-process**
Your code can read the function application settings values as environment variables, just like with any ASP.NET Core app. 

---

+ Your code can read the function app settings values as environment variables. For more information, see [Environment variables](<../functions_reference_java/12_View_logs_and_trace.md#environment-variables>).
+ Your code can read the function app settings values as environment variables. For more information, see [Environment variables](<../functions_reference_node/21_Environment_variables.md#environment-variables>).
+ Your code can read the function app settings values as environment variables. For more information, see [Environment variables](<../functions_reference_powershell/09_Environment_variables.md#environment-variables>).
+ Your code can read the function app settings values as environment variables. For more information, see [Environment variables](<../functions_reference_python/_index.md>).
