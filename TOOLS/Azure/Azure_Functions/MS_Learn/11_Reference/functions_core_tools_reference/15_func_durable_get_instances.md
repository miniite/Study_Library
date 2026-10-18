---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/15_func_durable_get_instances"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func durable get-instances`

[← `func azurecontainerapps deploy`](<14_func_azurecontainerapps_deploy.md>) · [`func durable get-runtime-status` →](<16_func_durable_get_runtime_status.md>) · section 15/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Returns the status of all orchestration instances. This command supports paging by using the `top` parameter.

```command
func durable get-instances
```

The `func durable get-instances` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--continuation-token`** | Token that indicates a specific page or section of the requests to return. |
| **`--connection-string-setting`** | Name of the app setting that contains the storage connection string to use. |
| **`--created-after`** | Get the instances created after this date and time (UTC). All ISO 8601 formatted datetimes are accepted. |
| **`--created-before`** | Get the instances created before a specific date and time (UTC). All ISO 8601 formatted datetimes are accepted. |
| **`--runtime-status`** | Get the instances whose status matches a specific status, including `running`, `completed`, and `failed`. You can provide one or more space-separated statuses. |
| **`--top`** | Limit the number of records returned in a given request. |
| **`--task-hub-name`** | Name of the Durable Functions task hub to use. |

For more information, see [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#query-all-orchestration-instances).
