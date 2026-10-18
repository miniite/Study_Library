---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/08_func_setup"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func setup`

[← `func quickstart`](<07_func_quickstart.md>) · [`func workload install` →](<09_func_workload_install.md>) · section 8/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prepares the local machine for running Azure Functions projects. Installs or verifies the host runtime, language workers, extension bundles, and templates for the stacks you specify. Supports profile-based version constraints, prerelease selection, noninteractive CI mode, and check-only mode.

```command
func setup [<PATH>] [options]
```

`--features` selects what to install or verify. The features and the workloads each one resolves are:

| Feature | Workloads installed |
| ----- | ----- |
| `node` | `host`, `bundles`, `node`, `node-worker`, `node-templates` |
| `python` | `host`, `bundles`, `python`, `python-worker`, `python-templates` |
| `go` | `host`, `bundles`, `go`, `go-worker` |
| `dotnet` | `host`, `dotnet`, `dotnet-templates` |
| `runtime` | `host`, `bundles` |
| `host` | `host` only |

`--features` is repeatable and accepts comma-separated values, so you can combine features in a single call (for example, `func setup --features node,python`). `dotnet-isolated` is accepted as an alias for `dotnet`.

| Option | Description |
| ----- | ----- |
| **`--features`** | Components to install or verify. Repeatable or comma-separated. See the table above for the workloads each feature installs. |
| **`--profile`** | Azure Functions profile to use for version constraints. Repeatable. Merged with `--profiles`. |
| **`--profiles`** | Comma-separated list of Azure Functions profiles to use for version constraints. |
| **`--install-policy`** | Install policy: `latest-compatible` (default) or `if-needed`. |
| **`--source`** | NuGet package source to use for workload resolution and installation. |
| **`--prerelease`** | Allow prerelease workload versions when resolving from the catalog. Default: enabled while workloads are in preview. |
| **`--non-interactive`** | Don't prompt for input. |
| **`--yes`**, **`-y`** | Answer yes to setup prompts. |
| **`--check`** | Verify whether the selected dependencies are installed, without making changes. |
| **`--output`** | Output mode: `plain` (default) or `json` (NDJSON). |

## `func workload`

Manages workloads installed for the Azure Functions CLI.

```command
func workload <subcommand>
```

Subcommands:

| Subcommand | Description |
| ----- | ----- |
| `func workload list` | List installed workloads. |
| `func workload search` | Search the workload catalog. |
| `func workload install` | Install a workload. |
| `func workload update` | Update an installed workload in place. |
| `func workload uninstall` | Uninstall a workload. |
| `func workload prune` | Remove inactive side-by-side workload installs. |

## `func workload list`

Lists installed workloads. By default, the command shows only the loaded version (highest-installed-semver) of each workload. Use `--all-versions` to see every side-by-side install.

```command
func workload list [options]
```

| Option | Description |
| ----- | ----- |
| **`--all-versions`**, **`-a`** | List every installed version of every workload. Default: loaded version only. |
| **`--json`** | Emit machine-readable JSON instead of a table. |

## `func workload search`

Searches the configured workload catalog for available workload packages.

```command
func workload search [<QUERY>] [options]
```

When you omit `<QUERY>`, the command lists all workloads in the catalog.

| Option | Description |
| ----- | ----- |
| **`--source`** | Catalog source URL to search. Defaults to the configured catalog. |
| **`--prerelease`** | Include prerelease versions in the results. Default: enabled while workloads are in preview. |
| **`--json`** | Emit machine-readable JSON instead of a table. |
