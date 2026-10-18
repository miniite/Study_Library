---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_versions/05_Locally_developed_application_vers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare Azure Functions runtime versions - Locally developed application versions

[← Retired versions](<04_Retired_versions.md>) · [overview ↑](<_index.md>) · section 5/5 of [Compare Azure Functions runtime versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how Azure Functions supports multiple versions of the runtime, and understand the differences between them and how to choose the one that's right for you.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Make the following updates to function apps to locally change the targeted versions.

### Visual Studio projects

Visual Studio creates Azure Functions projects that target runtime version 4.x. The project settings determine the runtime used for debugging and publishing. The following properties in the *.csproj* file define the target framework and Functions runtime version:

```xml
<TargetFramework>net8.0</TargetFramework>
<AzureFunctionsVersion>v4</AzureFunctionsVersion>
```

If you're using the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), you can choose, `net9.0`, `net8.0`, or `net48` as the target framework. You can also choose to use [preview support](<../../04_Languages_and_Development/dotnet_isolated_process_guide/19_Preview_NET_versions.md#preview-net-versions>) for `net10.0`. If you're using the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), you can choose `net8.0` or `net6.0`, and you must include the `Microsoft.NET.Sdk.Functions` extension set to at least `4.4.0`. .NET 10 isn't supported by the in-process model; if you are on the in-process model and wish to use .NET 10, [migrate your app to the isolated worker model](<../../10_Migration_Guides/migrate_dotnet_to_isolated_model/_index.md>).

.NET 6 was previously supported on the isolated worker model and the in-process model, but it reached the end of official support on [November 12, 2024][dotnet-policy].

.NET 7 was previously supported on the isolated worker model but reached the end of official support on [May 14, 2024][dotnet-policy].

[dotnet-policy]: https://dotnet.microsoft.com/platform/support/policy/dotnet-core#lifecycle

### Visual Studio Code and Azure Functions Core Tools

[Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) is used for command-line development and also by the [Azure Functions extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) for Visual Studio Code. For more information, see [Install the Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>).

For Visual Studio Code development, you might also need to update the user setting for the `azureFunctions.projectRuntime` to match the version of the tools installed. This setting also updates the templates and languages used during function app creation.

Go support is currently in public preview and requires Azure Functions runtime 4.x. For version requirements, see the [Go developer reference](<../../04_Languages_and_Development/functions_reference_go/01_Getting_started_Programming_model.md#prerequisites>).

## Related content

* [Develop Azure Functions locally by using Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>)
* [How to target Azure Functions runtime versions](<../set_runtime_version/_index.md>)
* [Release notes](https://github.com/Azure/azure-functions-host/releases)
