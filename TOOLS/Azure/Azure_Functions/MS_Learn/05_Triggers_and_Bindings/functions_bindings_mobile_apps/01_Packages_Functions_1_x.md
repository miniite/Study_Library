---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mobile_apps/01_Packages_Functions_1_x"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mobile-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mobile Apps bindings for Azure Functions - Packages - Functions 1.x

[← overview](<_index.md>) · [Input - example →](<02_Input_example.md>) · section 1/5 of [Mobile Apps bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Understand how to use Azure Mobile Apps bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mobile-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mobile-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Mobile Apps bindings are provided in the [Microsoft.Azure.WebJobs.Extensions.MobileApps](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.MobileApps) NuGet package, version 1.x.

The following table lists how to add support for the binding in each development environment.

| Development environment | To add support in Functions 1.x |
| --- | --- |
| Local development: C# class library | [Install the package](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs#add-bindings). |
| Local development: C# script, JavaScript, F# | Automatic |
| Portal development | Automatic |

## Input

The Mobile Apps input binding loads a record from a mobile table endpoint and passes it into your function. In C# and F# functions, any changes made to the record are automatically sent back to the table when the function exits successfully.
