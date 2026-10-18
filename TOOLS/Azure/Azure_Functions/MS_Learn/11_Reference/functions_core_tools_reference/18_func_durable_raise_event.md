---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/18_func_durable_raise_event"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func durable raise-event`

[← `func durable purge-history`](<17_func_durable_purge_history.md>) · [`func durable start-new` →](<19_func_durable_start_new.md>) · section 18/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Raises an event to the specified orchestration instance.

```command
func durable raise-event --event-name <EVENT_NAME> --event-data <DATA>
```

The `func durable raise-event` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting containing the storage connection string to use. |
| **`--event-data`** | Data to pass to the event, either inline or from a JSON file. For files, prefix the path to the file with an at sign (`@`), like `@path/to/file.json`. (Required) |
| **`--event-name`** | Name of the event to raise. (Required) |
| **`--id`** | ID of an orchestration instance. (Required) |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#send-events-to-instances).

## `func durable rewind`

Rewinds the specified orchestration instance.

```command
func durable rewind --id <INSTANCE_ID> --reason <REASON>
```

The `func durable rewind` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting containing the storage connection string to use. |
| **`--id`** | ID of an orchestration instance. (Required) |
| **`--reason`** | Reason for rewinding the orchestration. (Required) |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#rewind-orchestration-instances).
