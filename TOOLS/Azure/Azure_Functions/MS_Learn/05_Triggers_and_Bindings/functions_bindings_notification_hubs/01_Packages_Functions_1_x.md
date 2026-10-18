---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_notification_hubs/01_Packages_Functions_1_x"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-notification-hubs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Notification Hubs output bindings for Azure Functions - Packages: Functions 1.x

[← overview](<_index.md>) · [Example: template →](<02_Example_template.md>) · section 1/5 of [Azure Notification Hubs output bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use Azure Notification Hub output bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-notification-hubs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-notification-hubs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> [Support ended for version 1.x of the Azure Functions runtime on September 14, 2026](https://aka.ms/azure-functions-retirements/hostv1). [Migrate your apps to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4) for full support.

The Notification Hubs bindings are provided in the [Microsoft.Azure.WebJobs.Extensions.NotificationHubs](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.NotificationHubs) NuGet package, version 1.x.

The following table lists how to add support for the output binding in each development environment.

| Development environment | To add support in Functions 1.x |
| --- | --- |
| Local development: C# class library | [Install the package](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs#add-bindings). |
| Local development: C# script, JavaScript, F# | Automatic |
| Portal development | Automatic |

## Packages: Functions 2.x and higher

Output binding isn't available in Functions 2.x and higher.
