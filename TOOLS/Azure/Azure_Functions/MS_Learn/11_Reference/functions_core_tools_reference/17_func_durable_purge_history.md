---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/17_func_durable_purge_history"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func durable purge-history`

[← `func durable get-runtime-status`](<16_func_durable_get_runtime_status.md>) · [`func durable raise-event` →](<18_func_durable_raise_event.md>) · section 17/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Purges orchestration instance state, history, and blob storage for orchestrations older than the specified threshold.

```command
func durable purge-history
```

The `func durable purge-history` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting containing the storage connection string to use. |
| **`--created-after`** | Delete the history of instances created after this date/time (UTC). All ISO 8601 formatted datetime values are accepted. |
| **`--created-before`** | Delete the history of instances created before this date/time (UTC). All ISO 8601 formatted datetime values are accepted. |
| **`--runtime-status`** | Delete the history of instances whose status matches a specific status, including `completed`, `terminated`, `canceled`, and `failed`. Provide one or more space-separated statuses. If you don't include `--runtime-status`, instance history is deleted regardless of status. |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see the [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#purge-orchestration-instance-history).
