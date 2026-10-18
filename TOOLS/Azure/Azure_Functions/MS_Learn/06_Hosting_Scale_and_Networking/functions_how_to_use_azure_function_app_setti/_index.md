---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your function app

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure function app settings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, a function app provides the execution context for your individual functions. Function app behaviors apply to all functions hosted by a given function app. All functions in a function app must be of the same [language](<../../04_Languages_and_Development/supported_languages/_index.md>).

Individual functions in a function app are deployed together and are scaled together. All functions in the same function app share resources, per instance, as the function app scales.

Connection strings, environment variables, and other application settings are defined separately for each function app. Any data that must be shared between function apps should be stored externally in a persisted store.

## Sections (read in order)

1. [Get started in the Azure portal](<01_Get_started_in_the_Azure_portal.md>)
2. [Work with application settings](<02_Work_with_application_settings.md>)
3. [FTPS deployment settings](<03_FTPS_deployment_settings.md>)
4. [Hosting plan type](<04_Hosting_plan_type.md>)
5. [Plan migration](<05_Plan_migration.md>)
6. [Development limitations in the Azure portal](<06_Development_limitations_in_the_Azu.md>)
7. [Platform features](<07_Platform_features.md>)
