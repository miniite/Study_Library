---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/01_func_init"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func init`

[← overview](<_index.md>) · [`func new` →](<02_func_new.md>) · section 1/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Creates a new Functions project in a specific language.

```command
func init [<PROJECT_FOLDER>]
```

When you supply `<PROJECT_FOLDER>`, the command creates the project in a new folder with this name. Otherwise, it uses the current folder.

The `func init` command supports these options, which depend on the version:

**v4**

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--bundles-channel`**, **`-c`** | Extension bundle release channel. Supported values are: `GA` (default), `Preview`, and `Experimental`. Applicable only for non-.NET projects. |
| **`--configuration-profile`** | Initializes a project with a host configuration profile. The `--configuration-profile` option is currently in preview. For more information, see [Configuration profiles](#configuration-profiles). |
| **`--csx`** | Creates [.NET functions as C# script](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>). Valid only with `--worker-runtime dotnet`. |
| **`--docker`** | Creates a Dockerfile for a container by using a base image based on the chosen `--worker-runtime`. Use this option when you plan to deploy a containerized function app. |
| **`--docker-only`** |  Adds a Dockerfile to an existing project. Prompts for the worker-runtime if not specified or set in *local.settings.json*. Use this option when you plan to deploy a containerized function app and the project already exists. |
| **`--force`** | Initializes the project even when there are existing files in the project. This setting overwrites existing files with the same name. Other files in the project folder aren't affected. |
| **`--language`**, **`-l`** | Initializes a language-specific project. Currently supported when `--worker-runtime` is set to `node`. Options are `typescript` and `javascript`. You can also use `--worker-runtime javascript` or `--worker-runtime typescript`. |
| **`--managed-dependencies`**  | Installs managed dependencies. Currently, only the PowerShell worker runtime supports this feature. |
| **`--model`**, **`-m`** | Sets the programming model for a target language when more than one model is available. Supported options are `V1` and `V2` for Python, and `V3` and `V4` for Node.js. For more information, see the [Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>) and the [Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>). |
| **`--no-bundle`** | Don't configure extension bundle in *host.json*. Applicable only for non-.NET projects. |
| **`--no-docs`** | Skips generating the "Getting Started" documentation files. Applicable for Python projects. |
| **`--skip-npm-install`** | Skip running `npm install` after project creation. Applicable for Node.js projects. |
| **`--source-control`** | Controls whether a Git repository is created. By default, a repository isn't created. When `true`, a repository is created. |
| **`--worker-runtime`** | Sets the language runtime for the project. Supported values are: `csharp`, `dotnet`, `dotnet-isolated`, `javascript`, `node` (JavaScript), `powershell`, `python`, and `typescript`. For Java, use [Maven](<../../04_Languages_and_Development/functions_reference_java/_index.md>). To generate a language-agnostic project with just the project files, use `custom`. When not set, you're prompted to choose your runtime during initialization. |
| **`--target-framework`** | Sets the target framework for the function app project. Valid only with `--worker-runtime dotnet-isolated`. Supported values are: `net10.0` (preview), `net9.0`, `net8.0` (default), `net6.0`, and `net48` (.NET Framework 4.8). |

> **Note**
> When you use either the `--docker` or `--docker-only` option, Core Tools automatically creates the Dockerfile for C#, JavaScript, Python, and PowerShell functions. For Java functions, you must manually create the Dockerfile. For more information, see [Creating containerized function apps](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>).

**v1**

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--csx`** | Creates .NET functions as C# script. |
| **`--force`** | Initializes the project even when there are existing files in the project. This setting overwrites existing files with the same name. Other files in the project folder aren't affected. |
| **`--language`**, **`-l`** | Initializes a language-specific project. |
| **`--source-control`** | Controls whether a Git repository is created. By default, a repository isn't created. When `true`, a repository is created. |
| **`--worker-runtime`** | Sets the language runtime for the project. Supported values are: `csharp`, `javascript`, and `node` (JavaScript). When not set, you're prompted to choose your runtime during initialization. |

---

### Configuration profiles

> **Important**
> Support for configuration profiles is currently in preview.

When you use the `--configuration-profile` option, you create a predefined set of project configurations and settings. When you specify a configuration profile, initialization might skip all other initialization steps.

| Profile value | Description | Specific actions |
| ----- | ----- | ----- |
| `mcp-custom-handler` | Creates a project that uses [custom handlers](<../../04_Languages_and_Development/functions_custom_handlers/_index.md>) to host an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server that AI agents and other MCP clients can connect to. | • Configures the `"configurationProfile": "mcp-custom-handler"` element in the *host.json* file with specific custom handler settings.<br/>• Sets `MCP_EXTENSION_ENABLED` to `true` in *local.settings.json*. |

```command
func init [<PATH>] [options]
```

When you supply `<PATH>`, the project is created in that folder. Otherwise, the current folder is used.

The `func init` command supports these built-in options:

| Option | Description |
| ----- | ----- |
| **`--stack`**, **`-s`** | The stack to use for the project (for example, `python`, `node`, `dotnet`, `go`). Run `func workload list` to see the stacks contributed by your installed workloads. |
| **`--name`**, **`-n`** | The name of the function app project. |
| **`--language`**, **`-l`** | The programming language (for example, `C#`, `F#`, `JavaScript`, `TypeScript`, `Python`). Used when a stack supports more than one language. Supported values are computed from installed stack workloads. |
| **`--force`** | Reinitialize even when the target folder isn't empty. Clears the folder (except `.git`) before scaffolding. |

Workloads contribute additional options that are grouped under the workload's name in `func init --help`. See [workload-specific options](#workload-specific-options) for the per-stack options.

If no workload provides the requested stack, the CLI prints a hint pointing at `func workload install` and exits with a nonzero exit code.

### Workload-specific options

The `init` command expands when you install one or more of these workloads: 

**`dotnet`**

| Option | Description |
| ----- | ----- |
| **`--target-framework`**, **`-tfm`** | The target .NET framework for the project (for example, `net10.0`). Default: `net10.0`. |

The .NET initializer doesn't write an extension bundle block, so `--no-bundles` and `--bundles-channel` aren't applicable.

**`node`**

| Option | Description |
| ----- | ----- |
| **`--no-bundles`** | Skip writing the default `extensionBundle` block in *host.json*. |
| **`--bundles-channel`**, **`-c`** | Extension bundle release channel: `GA` (default), `Preview`, or `Experimental`. |
| **`--skip-npm-install`** | Skip running `npm install` after project creation. |

**`python`**

| Option | Description |
| ----- | ----- |
| **`--no-bundles`** | Skip writing the default `extensionBundle` block in *host.json*. |
| **`--bundles-channel`**, **`-c`** | Extension bundle release channel: `GA` (default), `Preview`, or `Experimental`. |

**`go`**

| Option | Description |
| ----- | ----- |
| **`--no-bundles`** | Skip writing the default `extensionBundle` block in *host.json*. |
| **`--bundles-channel`**, **`-c`** | Extension bundle release channel: `GA` (default), `Preview`, or `Experimental`. |
| **`--skip-go-mod-tidy`** | Skip running `go mod tidy` after project creation. |

---

When more than one installed workload contributes the same option, the option appears once in `func init --help`. 

### Shared options 

Currently, the shared options are `--no-bundles` and `--bundles-channel`. The default extension bundle ID that you write to *host.json* depends on the selected channel:

| Channel | Bundle ID |
| ----- | ----- |
| `GA` (default) | `Microsoft.Azure.Functions.ExtensionBundle` |
| `Preview` | `Microsoft.Azure.Functions.ExtensionBundle.Preview` |
| `Experimental` | `Microsoft.Azure.Functions.ExtensionBundle.Experimental` |

The default version range is `[4.*, 5.0.0)`.
