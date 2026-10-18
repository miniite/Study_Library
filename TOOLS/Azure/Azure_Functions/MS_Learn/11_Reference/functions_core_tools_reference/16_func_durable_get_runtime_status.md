---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/16_func_durable_get_runtime_status"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func durable get-runtime-status`

[← `func durable get-instances`](<15_func_durable_get_instances.md>) · [`func durable purge-history` →](<17_func_durable_purge_history.md>) · section 16/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Returns the status of a specified orchestration instance.

```command
func durable get-runtime-status --id <INSTANCE_ID>
```

The `func durable get-runtime-status` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting containing the storage connection string to use. |
| **`--id`** | ID of an orchestration instance. (Required) |
| **`--show-input`** | When set, the response includes the input of the function. |
| **`--show-output`** | When set, the response includes the execution history. |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#query-instances).
