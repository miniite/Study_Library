---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/11_Configure_binding_extensions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Configure binding extensions

[← Work with app settings locally](<10_Work_with_app_settings_locally.md>) · [Core Tools versions →](<12_Core_Tools_versions.md>) · section 11/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) are implemented as .NET extension (NuGet) packages. To be able to use a specific binding extension, that extension must be installed in the project.

For C# class library projects, add references to the specific NuGet packages for the binding extensions required by your functions. C# script (.csx) project must use [extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).
Functions provides _extension bundles_ to make it easy to work with binding extensions in your project. Extension bundles, which are versioned and defined in the host.json file, install a complete set of compatible binding extension packages for your app. Your *host.json* file should already have extension bundles enabled. If for some reason you need to add or update the extension bundle in the *host.json* file, see [Extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).

If you must use a binding extension or an extension version not in a supported bundle, you need to manually install extensions. For such rare scenarios, see the [`func extensions install`](<../../11_Reference/functions_core_tools_reference/20_func_extensions_install.md#func-extensions-install>) command.
