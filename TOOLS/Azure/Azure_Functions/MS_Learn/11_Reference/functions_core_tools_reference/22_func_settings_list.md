---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/22_func_settings_list"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func settings list`

[← `func kubernetes deploy`](<21_func_kubernetes_deploy.md>) · [Global options →](<23_Global_options.md>) · section 22/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Outputs a list of settings in the `Values` collection in the [local.settings.json file]. 

```command
func settings list
```

The output also includes connection strings from the `ConnectionStrings` collection. By default, the command masks values for security. Use the `--showValue` option to display the actual value.

The `func settings list` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--showValue`**, **`-a`** | Show the actual unmasked values in the output. |

## `func templates list`

Lists the available function (trigger) templates.

The `func templates list` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--language`**, **`-l`** | Language for which to filter returned templates. Returns all languages by default. |
