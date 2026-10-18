---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_register"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-register"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register Azure Functions binding extensions

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-register)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to register Azure Functions binding extensions so that the triggers and bindings that the extension defines can be used in your function code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-register](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-register); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions runtime natively runs HTTP and timer triggers. The behaviors of the other supported [triggers and bindings](<functions_triggers_bindings/_index.md>) are implemented in separate extension packages.

Projects that use a .NET class library use binding extensions that are installed in the project as NuGet packages.

Extension bundles allow non-.NET apps to use binding extensions without having to interact with .NET infrastructure.

## Extension bundles

Extension bundles add a predefined set of compatible binding extensions to your function app. Extension bundles are versioned. Each version contains a specific set of binding extensions that are verified to work together. Select a bundle version based on the extensions that you need in your app.

When you create an Azure Functions project from a non-.NET template, extension bundles are already enabled in the app's `host.json` file.

When possible, use the latest version range to obtain optimal app performance and access to the latest features. To learn more about extension bundles, see [Azure Functions extension bundles](<extension_bundles/_index.md>).

In the unlikely event that you can't use an extension bundle, you must instead explicitly install extensions.

## Explicitly install extensions

For projects that use a compiled C# class library, you install the NuGet packages for the extensions that you need as you normally would in your apps. For more information, see the [Visual Studio Code developer guide](<../04_Languages_and_Development/functions_develop_vs_code/13_Install_binding_extensions.md#install-binding-extensions>) or the [Visual Studio developer guide](<../04_Languages_and_Development/functions_develop_vs/05_Add_bindings.md#add-bindings>).

Make sure to obtain the correct package, because the namespace differs depending on the execution model:

| Execution model | Namespace |
| ----- | ----- |
| [Isolated worker process](<../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) | `Microsoft.Azure.Functions.Worker.Extensions.*`|
| [In-process](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) | `Microsoft.Azure.WebJobs.Extensions.*` |

Azure Functions provides extension bundles for non-.NET projects. These bundles contain a full set of binding extensions that are verified to be compatible. If you're having compatibility problems between two or more binding extensions, review compatible combinations of extension versions. For supported combinations of binding extensions, see the [release page for extension bundles](https://github.com/Azure/azure-functions-extension-bundles/releases).

There are cases when you can't use extension bundles, such as when you need to use a specific prerelease version of a specific extension. In these rare cases, you must manually install any required binding extensions in a C# project file that references the specific extensions that your app requires.

To manually install binding extensions:

1. Remove the extension bundle reference from your `host.json` file.

1. Use the [`func extensions install`](<../11_Reference/functions_core_tools_reference/20_func_extensions_install.md#func-extensions-install>) command in Azure Functions Core Tools to generate the required `extensions.csproj` file in the root of your local project.

1. Edit the `extensions.csproj` file by explicitly adding a `PackageReference` element for every specific binding extension and version that your app requires.

1. Validate your app functionality locally and then redeploy your project, including `extensions.csproj`, to your function app in Azure.  

As soon as possible, you should [switch your app back to using the latest supported extension bundle](<extension_bundles/_index.md>).

## Related content

- [Azure Functions trigger and binding example](<functions_triggers_bindings/01_Trigger_and_binding_definitions.md#trigger-and-binding-definitions>)
- [Azure Functions extension bundles](<extension_bundles/_index.md>)
