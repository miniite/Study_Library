---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_powershell"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions PowerShell developer guide

**Learn page, split into 12 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to develop functions by using PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides details about how you write Azure Functions using PowerShell.

A PowerShell Azure function (function) is represented as a PowerShell script that executes when triggered. Each function script has a related `function.json` file that defines how the function behaves, such as how it's triggered and its input and output parameters. To learn more, see [Azure Functions triggers and bindings concepts](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).

Like other kinds of functions, PowerShell script functions take in parameters that match the names of all the input bindings defined in the `function.json` file. A `TriggerMetadata` parameter is also passed that contains additional information on the trigger that started the function.

This article assumes that you have already read the [Azure Functions developer guide](<../functions_reference/_index.md>). It also assumes that you completed the [Functions quickstart for PowerShell](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>) to create your first PowerShell function.

## Sections (read in order)

1. [Folder structure](<01_Folder_structure.md>)
2. [Defining a PowerShell script as a function](<02_Defining_a_PowerShell_script_as_a.md>)
3. [Bindings](<03_Bindings.md>)
4. [Logging](<04_Logging.md>)
5. [Triggers and bindings types](<05_Triggers_and_bindings_types.md>)
6. [PowerShell profile](<06_PowerShell_profile.md>)
7. [PowerShell versions](<07_PowerShell_versions.md>)
8. [Dependency management](<08_Dependency_management.md>)
9. [Environment variables](<09_Environment_variables.md>)
10. [Concurrency](<10_Concurrency.md>)
11. [Use PowerShell modules by configuring an entryPoint](<11_Use_PowerShell_modules_by_configur.md>)
12. [Considerations for PowerShell functions](<12_Considerations_for_PowerShell_func.md>)
