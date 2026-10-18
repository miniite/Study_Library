---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/04_func_run_v1_only"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func run` (v1 only)

[← `func pack`](<03_func_pack.md>) · [`func start` →](<05_func_start.md>) · section 4/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> This command applies only to version 1 of Core Tools and is deprecated. For version 4, use `func start` and [call the function endpoint directly](<../../04_Languages_and_Development/functions_run_local/06_Run_a_local_function.md#run-a-local-function>).

Invokes a function directly, similar to running a function by using the **Test** tab in the Azure portal.

```command
func run
```

The `func run` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--content`** | Inline content passed to the function. |
| **`--debug`** | Attach a debugger to the host process before running the function.|
| **`--file`** | The file name to use as content.|
| **`--no-interactive`** | Doesn't prompt for input, which is useful for automation scenarios. |
| **`--timeout`** | Time to wait (in seconds) until the local Functions host is ready.|

For example, to call an HTTP-triggered function and pass content body, run this command:

```command
func run MyHttpTrigger --content '{\"name\": \"Azure\"}'
```
