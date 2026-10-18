---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/23_Global_options"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - Global options

[← `func settings list`](<22_func_settings_list.md>) · [Available workloads →](<24_Available_workloads.md>) · section 23/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Most Core Tools commands support these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--script-root`** | Sets the root directory of the function app and changes the working directory for the command. |
| **`--verbose`** | Enables verbose output for detailed logging. Not all commands support this option. |
| **`--offline`** | Runs in offline mode, without making external network calls. The `func start`, `func init`, and `func new` commands support this option. You can also set it through the `FUNCTIONS_CORE_TOOLS_OFFLINE` environment variable. |
| **`--version`**, **`-v`** | Displays the version of Azure Functions Core Tools. |
| **`--help`**, **`-h`** | Displays help information. |
| **`--pause-on-error`** | Pauses for additional input before exiting the process. This option is useful when you launch Core Tools from an integrated development environment (IDE). |

Most commands support these options:

| Option | Description |
| ----- | ----- |
| **`--help`**, **`-h`** | Display help for the command. |
| **`--version`** | Display the Azure Functions CLI version. Use `--verbose` together with `--version` for detailed build information. |
| **`--verbose`** | Enable verbose output. Propagates to all subcommands. When passed at the root with no subcommand, prints detailed build, runtime, OS, and architecture information. |
