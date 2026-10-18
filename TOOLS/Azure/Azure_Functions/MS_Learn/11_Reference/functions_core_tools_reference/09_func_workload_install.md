---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/09_func_workload_install"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func workload install`

[← `func setup`](<08_func_setup.md>) · [`func workload update` →](<10_func_workload_update.md>) · section 9/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Resolves a workload package ID (or alias) through the configured catalog and installs it.

```command
func workload install <ID> [options]
```

`<ID>` can be a workload package ID, an alias (for example, `python`), or a path to a local workload package file.

| Option | Description |
| ----- | ----- |
| **`--version`**, **`-v`** | Specific version to install. Default: the latest stable version in the catalog. |
| **`--source`** | Catalog source URL or local directory to resolve from. Default: the configured catalog. |
| **`--prerelease`** | Allow prerelease versions when resolving from the catalog. Default: enabled while workloads are in preview. |
| **`--force`**, **`-f`** | Overwrite an existing install of the same ID and version. Also skips the "use update instead" prompt. |
| **`--exact`**, **`-e`** | Disable alias matching. `<ID>` must be the literal package ID. |

If a version of the workload is already installed, the CLI prompts you to use `func workload update` instead. Noninteractive contexts treat the prompt as a decline.
