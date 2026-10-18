---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/19_func_durable_start_new"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func durable start-new`

[← `func durable raise-event`](<18_func_durable_raise_event.md>) · [`func extensions install` →](<20_func_extensions_install.md>) · section 19/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starts a new instance of the specified orchestrator function.

```command
func durable start-new --id <INSTANCE_ID> --function-name <FUNCTION_NAME> --input <INPUT>
```

The `func durable start-new` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting containing the storage connection string to use. |
| **`--function-name`** | Name of the orchestrator function to start. (Required) |
| **`--id`** | Specifies the ID of an orchestration instance. (Required) |
| **`--input`** | Input to the orchestrator function, either inline or from a JSON file. For files, prefix the path to the file with an ampersand (`@`), like `@path/to/file.json`. (Required) |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#start-instances).

## `func durable terminate`

Ends the specified orchestration instance.

```command
func durable terminate --id <INSTANCE_ID> --reason <REASON>
```

The `func durable terminate` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting containing the storage connection string to use. |
| **`--id`** | Specifies the ID of an orchestration instance. (Required) |
| **`--reason`** | Reason for ending the orchestration. (Required) |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see the [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#terminate-orchestration-instances).
