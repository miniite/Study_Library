---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/10_func_workload_update"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func workload update`

[← `func workload install`](<09_func_workload_install.md>) · [`func azure functionapp` →](<11_func_azure_functionapp.md>) · section 10/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Performs an in-place atomic version swap for an installed workload. Updates aren't side-by-side; for side-by-side installs use `func workload install --force`.

```command
func workload update [<ID>] [options]
```

Pass an `<ID>` to update a single workload, or `--all` to update every installed workload. Specify exactly one of these two options.

| Option | Description |
| ----- | ----- |
| **`--version`**, **`-v`** | Installed version to replace. Default: the highest installed version. |
| **`--all`** | Update every installed workload. Mutually exclusive with `<ID>`. |
| **`--major`** | Allow crossing a major-version boundary. Default: same major only. |
| **`--source`** | Catalog source URL or local directory to resolve from. Default: the configured catalog. |
| **`--prerelease`** | Allow prerelease versions when resolving from the catalog. Default: enabled while workloads are in preview. |
| **`--exact`**, **`-e`** | Disable alias matching. `<ID>` must be the literal package ID. |

## `func workload uninstall`

Removes one or all installed versions of a workload.

```command
func workload uninstall <ID> [options]
```

| Option | Description |
| ----- | ----- |
| **`--version`**, **`-v`** | Specific version to uninstall. Default: the only installed version. |
| **`--all-versions`**, **`-a`** | Uninstall every installed version of the workload. Mutually exclusive with `--version`. |
| **`--exact`**, **`-e`** | Disable alias matching. `<ID>` must be the literal package ID. |

## `func workload prune`

Removes inactive side-by-side workload installs. For each in-scope package ID, the command keeps the highest installed version and uninstalls older versions. This command is local-only and never touches the catalog.

```command
func workload prune [<ID>] [options]
```

When you omit `<ID>`, the command prunes every installed workload.

| Option | Description |
| ----- | ----- |
| **`--exact`**, **`-e`** | Disable alias matching. `<ID>` must be the literal package ID. |
