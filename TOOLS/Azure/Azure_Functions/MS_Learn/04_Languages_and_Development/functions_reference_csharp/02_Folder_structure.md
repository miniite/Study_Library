---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp/02_Folder_structure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference - Folder structure

[← How .csx works](<01_How_csx_works.md>) · [Create a C# script app →](<03_Create_a_C_script_app.md>) · section 2/48 of [Azure Functions legacy C# script (.csx) developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/48)** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The folder structure for a C# script project looks like the following example:

```
FunctionsProject
 | - MyFirstFunction
 | | - run.csx
 | | - function.json
 | | - function.proj
 | - MySecondFunction
 | | - run.csx
 | | - function.json
 | | - function.proj
 | - host.json
 | - local.settings.json
```

There's a shared [host.json](<../../11_Reference/functions_host_json/_index.md>) file that can be used to configure the function app and a [local.settings.json](<../functions_develop_local/03_Local_project_files.md#local-settings-file>) file used during local development. Each function has its own code file (.csx) and binding configuration file (function.json).

Bindings are defined in extension packages. By default, the [supported set of Functions extension NuGet packages](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>) are made available to your C# script function app by using extension bundles. To learn more, see [Extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).
