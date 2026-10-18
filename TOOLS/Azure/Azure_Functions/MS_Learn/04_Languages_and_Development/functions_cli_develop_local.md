---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_cli_develop_local"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-cli-develop-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using the Azure Functions CLI (preview)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-cli-develop-local)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to develop and test Azure Functions projects locally using the Azure Functions CLI (v5), which uses a workload-based architecture for modular stack-specific tooling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-cli-develop-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-cli-develop-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions CLI is the next major version (v5) of the local development runtime and tooling for Azure Functions. This version of func.exe features a workload-based architecture, so you only download what you need for the stack you develop on.

> **Important**
> The Azure Functions CLI (v5) is currently in preview. This preview version doesn't yet support Java and PowerShell. To work with currently unsupported languages, continue to use [Azure Functions Core Tools v4](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-core-tools-reference).

There are two command-line tools that ship as `func.exe` for Azure Functions:

| | [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local) | [Azure Functions CLI](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-cli-develop-local) |
| --- | --- | --- |
| **func.exe version** | v4 | v5 |
| **Support level** | General availability (GA) | Preview |
| **Install footprint** | Full binary that includes all commands and capabilities for all native languages. | Small base install, plus workloads per-language and other features you add as needed. The host ships as its own workload, so you get the latest host version without re-downloading the CLI. |
| **Use when...** | You need full GA support for all development workflows. | You want a lightweight, workload-based experience with new features like quickstart templates and profiles that keep your local environment in sync with your Azure hosting plan configuration. |

For the command reference, see [Azure Functions CLI reference](<../11_Reference/functions_core_tools_reference/_index.md>). 

Examples are currently unavailable due to lack of language stack support.

## Install the Azure Functions CLI

The Azure Functions CLI is distributed as a small base install plus workloads that you add for the stacks you develop in. After installation, the `func` binary is on your `PATH`.

> **Note**
> The installation method might change between preview and general availability.

**Windows**

```powershell
iex "& { $(irm https://aka.ms/func-cli/install.ps1) } -Prerelease"
```

**macOS/Linux**

```bash
curl -sSL https://aka.ms/func-cli/install.sh | bash -s -- --prerelease
```

---

If you're upgrading from a previous install, add `-Force` (PowerShell) or `--force` (Bash) to the command.

Verify the install:

```command
func --version
```

After you install the base CLI, install the workloads for your stack. The fastest way is [`func setup`](<../11_Reference/functions_core_tools_reference/08_func_setup.md#func-setup>), which installs the host, the language worker, the extension bundles (when needed), the stack workload, and the templates workload in one step. 
For example:

```command
func setup --features dotnet
```

```command
func setup --features node
```

```command
func setup --features python
```

```command
func setup --features go
```

You can also install workloads individually by using [`func workload install`](<../11_Reference/functions_core_tools_reference/09_func_workload_install.md#func-workload-install>). Either way, the first time you run `func init`, `func new`, or `func run` without the necessary workloads installed, the CLI prompts you to install them.

## Workloads

The Azure Functions CLI uses a **workload model**. The base `func` install is small and language-agnostic. You install **workloads** on demand to get stack-specific tooling, the Functions host, language workers, extension bundles, and templates.

Workloads fall into these categories:

- **Host**: The Azure Functions host runtime that `func run` uses.
- **Bundles**: Prebuilt extension bundle artifacts so triggers and bindings work out of the box (required for non-.NET stacks).
- **Stack**: Language-specific project tooling (for example, `python`, `node`, `dotnet`).
- **Worker**: The language worker the host uses at run time (for example, `python-worker`, `node-worker`).
- **Templates**: Function templates surfaced by `func new` (for example, `python-templates`, `node-templates`).

For the full list of available workloads and their descriptions, see [Available workloads](<../11_Reference/functions_core_tools_reference/24_Available_workloads.md#available-workloads>) in the CLI reference.

### First-run experience

The first time you run `func init`, `func new`, or `func run`, the CLI checks whether the workloads required for your scenario are installed. If they aren't, the CLI prompts you to install them. Accepting the prompt installs the recommended set for the stack you chose. You can decline the prompt and install workloads manually by using `func workload install`, or run [`func setup`](<../11_Reference/functions_core_tools_reference/08_func_setup.md#func-setup>) to provision the standard set non-interactively.

### Workload updates

Run `func workload search` periodically to check for newly available workloads. Continue using [Core Tools (v4)](<functions_run_local/_index.md>) for unsupported stacks or when you need specific GA features of Core Tools.

## Create a local project

To create a new Functions project, use the [`func init`](<../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command.

```command
func init MyProjFolder --stack dotnet
```

```command
func init MyProjFolder --stack node --language javascript
```

```command
func init MyProjFolder --stack node --language typescript
```

```command
func init MyProjFolder --stack python
```

```command
func init MyProjFolder --stack go
```

The `--stack` option specifies which language stack to use. The installed workload for that stack provides the scaffolding.

## Create a function

To add a function from a template, use the [`func new`](<../11_Reference/functions_core_tools_reference/02_func_new.md#func-new>) command.

```command
func new --template "HTTP trigger" --name MyHttpTrigger
```

## Run functions locally

To start the Functions host and run your project, use [`func run`](<../11_Reference/functions_core_tools_reference/06_func_run.md#func-run>):

```command
func run
```

`func start` is preserved as a backward-compatible alias. The host automatically manages Azurite (local storage emulator) unless you pass `--no-azurite`.

## Scaffold from quickstart templates

To browse and scaffold complete sample apps (HTTP APIs, queue workers, Durable Functions orchestrations), use [`func quickstart`](<../11_Reference/functions_core_tools_reference/07_func_quickstart.md#func-quickstart>):

```command
func quickstart --stack dotnet --resource http
```

```command
func quickstart --stack node --resource http
```

```command
func quickstart --stack python --resource http
```

```command
func quickstart --stack go --resource http
```

## Manage workloads

Use `func workload` to install, update, and remove workloads. For the full list of subcommands and options, see [`func workload`](<../11_Reference/functions_core_tools_reference/08_func_setup.md#func-workload>) in the CLI reference.

## Profiles

Profiles encode version constraints for the host, extension bundles, and workers. Apply a profile at runtime by using `func run --profile <name>`. For the full list of subcommands and options, see [`func profile`](<../11_Reference/functions_core_tools_reference/07_func_quickstart.md#func-profile>) in the CLI reference.

## Related content

- [Azure Functions CLI reference](<../11_Reference/functions_core_tools_reference/_index.md>)
- [Develop Azure Functions locally by using Core Tools](<functions_run_local/_index.md>)
- [Azure Functions Core Tools on GitHub](https://github.com/azure/azure-functions-cli)
