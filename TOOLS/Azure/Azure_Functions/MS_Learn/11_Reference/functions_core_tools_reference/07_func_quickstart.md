---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/07_func_quickstart"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func quickstart`

[← `func run`](<06_func_run.md>) · [`func setup` →](<08_func_setup.md>) · section 7/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Browses and scaffolds complete function apps from the Azure Functions quickstart template catalog. Quickstart templates are full sample apps, such as an HTTP API, a queue-triggered worker, or a Durable Functions orchestration. Stack workloads contribute the language-specific resolvers. The catalog is fetched at command-invocation time.

```command
func quickstart [<PATH>] [options]
```

When you supply `<PATH>`, the project is created in that folder. Otherwise, the current folder is used.

The `func quickstart` command supports these options:

| Option | Description |
| ----- | ----- |
| **`--stack`**, **`-s`** | The stack to use, such as `python`, `node`, or `dotnet`. |
| **`--language`**, **`-l`** | The programming language. Supported values come from installed quickstart providers. |
| **`--template`**, **`-t`** | Template ID from the catalog, such as `http-trigger-python-azd`. Skips all interactive prompts. |
| **`--resource`**, **`-r`** | Filter by trigger or binding resource, such as `http`, `timer`, `blob`, `eventhub`, `servicebus`, `cosmos`, `sql`, `mcp`, or `durable`. |
| **`--iac`** | Filter by infrastructure-as-code type, such as `bicep`, `terraform`, or `none`. |
| **`--search`** | Case-insensitive substring filter applied to template names and descriptions. |
| **`--fetch`** | Catalog fetch strategy: `auto` (default), `git`, or `http`. `auto` probes for `git` and falls back to HTTP. |
| **`--force`** | Scaffold even when the target folder isn't empty. Clears the folder (except `.git`) before scaffolding. |

Subcommands:

| Subcommand | Description |
| ----- | ----- |
| `func quickstart list` | List available templates in the catalog. |
| `func quickstart info` | Show details about a specific template. |

## `func quickstart list`

Lists available templates from the catalog, optionally filtered.

```command
func quickstart list [options]
```

| Option | Description |
| ----- | ----- |
| **`--stack`**, **`-s`** | The stack to use, such as `python`, `node`, or `dotnet`. |
| **`--language`**, **`-l`** | The programming language. Supported values come from installed quickstart providers. |
| **`--resource`**, **`-r`** | Filter by trigger or binding resource. |
| **`--iac`** | Filter by infrastructure-as-code type. |
| **`--search`** | Case-insensitive substring match against IDs, template names, resource type, Infrastructure as Code type, and descriptions. |
| **`--json`** | Emit machine-readable JSON instead of a table. |

## `func quickstart info`

Displays detailed information about a specific template.

```command
func quickstart info <ID> [options]
```

`<ID>` is the template ID from the catalog. Use `func quickstart list` to discover available IDs.

| Option | Description |
| ----- | ----- |
| **`--json`** | Emit machine-readable JSON instead of formatted output. |

## `func profile`

Inspects and manages Azure Functions CLI profiles. Profiles encode version constraints, such as the host version range, extension bundle version range, and worker version ranges. They also define inheritance from other profiles. Profile sources include project-local (`.func/profiles/`), user-global (`~/.azure-functions/profiles/`), and built-in profiles. Use the `func run --profile <name>` option to select which profile's constraints apply when launching the host.

```command
func profile <subcommand>
```

Subcommands:

| Subcommand | Description |
| ----- | ----- |
| `func profile list` | List profiles available from project, user, and built-in sources. |
| `func profile show` | Show details for a profile. |
| `func profile set` | Set the default profile for a project. |

## `func profile list`

Lists profiles available from project, user, and built-in sources. Renders a table of name, source, host version, extension bundle, and status.

```command
func profile list [<PATH>] [options]
```

| Option | Description |
| ----- | ----- |
| **`--source`** | Comma-separated list of sources to include: `project`, `user`, `built-in`. Defaults to all sources. |
| **`--json`** | Emit machine-readable JSON instead of a table. |

## `func profile show`

Shows details for a single profile, either resolved (with inherited values applied) or raw (definition as written, without inheritance expansion).

```command
func profile show <NAME> [<PATH>] [options]
```

| Option | Description |
| ----- | ----- |
| **`--raw`** | Show the raw profile definition without inherited values. |

## `func profile set`

Sets the default profile for a Functions project by writing the profile name into the project's `.func/config.json`. If the profile isn't already in the project's profiles list, adds it.

```command
func profile set <NAME> [<PATH>]
```
