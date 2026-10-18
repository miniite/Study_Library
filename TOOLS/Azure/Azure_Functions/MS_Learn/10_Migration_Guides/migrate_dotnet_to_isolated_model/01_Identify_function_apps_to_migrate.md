---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_dotnet_to_isolated_model/01_Identify_function_apps_to_migrate"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate C# apps from the in-process model to the isolated worker model - Identify function apps to migrate

[← overview](<_index.md>) · [Migrate your local project →](<02_Migrate_your_local_project.md>) · section 1/11 of [Migrate C# apps from the in-process model to the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn how to migrate your existing C# function apps running on .NET in the in-process model to the isolated worker model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following Azure PowerShell script to generate a list of function apps in your subscription that currently use the in-process model.

The script uses the subscription that Azure PowerShell is currently configured to use. You can change the subscription by first running `Set-AzContext -Subscription '<YOUR SUBSCRIPTION ID>'` and replacing `<YOUR SUBSCRIPTION ID>` with the ID of the subscription you want to evaluate.

```azurepowershell-interactive
$FunctionApps = Get-AzFunctionApp

$AppInfo = @{}

foreach ($App in $FunctionApps)
{
     if ($App.Runtime -eq 'dotnet')
     {
          $AppInfo.Add($App.Name, $App.Runtime)
     }
}

$AppInfo
```

## Choose your target .NET version

When migrating to the isolated worker model, choose your target based on whether your function app and its dependencies can run on .NET (formerly .NET Core):

- If your app and its dependencies can run on .NET, target .NET 10.
- If your app depends on libraries or APIs available only in .NET Framework, target .NET Framework 4.8.

## Prepare for migration

Before you migrate an app to the isolated worker model, thoroughly review the contents of this guide. Also, familiarize yourself with the features of the [isolated worker model][isolated-guide] and the [differences between the two models](<../../04_Languages_and_Development/dotnet_isolated_in_process_differences/_index.md>).

To migrate the application:

1. Migrate your local project to the isolated worker model by following the steps in [Migrate your local project](#migrate-your-local-project).
1. After migrating your project, fully test the app locally by using version 4.x of the [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>).
1. [Update your function app in Azure](#update-your-function-app-in-azure) to the isolated model.
