---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/02_func_new"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func new`

[← `func init`](<01_func_init.md>) · [`func pack` →](<03_func_pack.md>) · section 2/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Creates a new function in the current project based on a template.

```command
func new
```

The `func new` command supports these options, which depend on the version:

**v4**

| Option     | Description                            |
| ------------------------------------------ | -------------------------------------- |
| **`--authlevel`**, **`-a`** | Sets the authorization level for an HTTP trigger. Supported values are: `function`, `anonymous`, `admin`. Authorization isn't enforced when running locally. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>). |
| **`--csx`** | Generates the same C# script (.csx) templates used in version 1 and in the portal. |
| **`--file`**, **`-f`** | The target file for the new function. For Python v2 projects, specifies the file to add the function to (defaults to *function_app.py*). For Node.js v4 projects, specifies the output file name in the `src/functions` folder. Not applicable for compiled .NET projects. |
| **`--name`**, **`-n`** | The function name. |
| **`--template`**, **`-t`** | Use the `func templates list` command to see the complete list of available templates for each supported language.   |

**v1**

| Option     | Description                            |
| ------------------------------------------ | -------------------------------------- |
| **`--language`**, **`-l`**| The template programming language, such as C# or JavaScript. This option is required. |
| **`--name`**, **`-n`** | The function name. |
| **`--template`**, **`-t`** | Use the `func templates list` command to see the complete list of available templates for each supported language.   |

---

For more information, see [Create a function](<../../04_Languages_and_Development/functions_run_local/_index.md>).

```command
func new [<PATH>] [options]
```

> **Important**
> `func new` is currently a preview stub. It prints a workload-install hint and exits with a nonzero exit code until a templates workload is installed and wired in. Template-specific options are hydrated dynamically from template metadata, so adding a new template option doesn't require a CLI release.

The `func new` command supports these built-in options:

| Option | Description |
| ----- | ----- |
| **`--name`**, **`-n`** | The function name. |
| **`--template`**, **`-t`** | The function template name. Available templates come from the installed `<stack>-templates` workload for the project's stack. |
| **`--force`** | Overwrite existing files. |

Additional options are contributed dynamically by the selected template. Run `func new --template <name> --help` to see the options for a specific template.

If no templates workload is installed for the current project, the CLI prints a hint pointing at `func workload install`.

## `func logs`

Gets logs for functions running in a Kubernetes cluster.

```command
func logs --platform kubernetes --name <APP_NAME>
```

The `func logs` command supports these options:

| Option | Description |
| --- | --- |
| **`--platform`** | Hosting platform for the function app. Valid options: `kubernetes`. |
| **`--name`** | Function app name in Azure. |

For more information, see [Azure Functions on Kubernetes with KEDA](<../../08_Deployment_and_Integration/functions_kubernetes_keda.md>).
