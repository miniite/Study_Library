---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/24_Available_workloads"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - Available workloads

[← Global options](<23_Global_options.md>) · [overview ↑](<_index.md>) · section 24/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run `func workload search` to see the current catalog. The following workloads are currently available:

| Name | Description |
| ----- | ----- |
| `host` | The Azure Functions host runtime used by `func run`. |
| `bundles` | Install [extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>), which enable all binding extensions. Use this workload for any non-.NET stack. .NET projects don't use this workload. Instead, they reference extensions directly in their projects. |
| `dotnet` | Azure Functions CLI tooling for .NET (C#, F#) projects. Also contributes templates for `func quickstart`. .NET doesn't require a separate worker workload, because the worker is part of the compiled project itself. |
| `dotnet-templates` | Function-scaffold templates for .NET isolated worker projects. |
| `python` | Azure Functions CLI tooling for Python projects. Also contributes templates for `func quickstart`. |
| `python-worker` | The Python language worker used by the Functions host. |
| `python-templates` | Function-scaffold templates for Python (v1 and v2 programming models). |
| `node` | Azure Functions CLI tooling for Node.js projects (JavaScript, TypeScript). Also contributes templates for `func quickstart`. |
| `node-worker` | The Node.js language worker used by the Functions host. |
| `node-templates` | Function-scaffold templates for Node.js (JavaScript, TypeScript). |
| `go` | Azure Functions CLI tooling for Go projects. Also contributes templates for `func quickstart`. |
| `go-worker` | The Go language worker used by the Functions host. |

>**Note**
>Not all Functions language stacks are currently available as workloads. Java and PowerShell stacks aren't currently supported in the Azure Functions CLI.

[local.settings.json file]: functions-develop-local.md#local-settings-file
