---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/12_func_azure_functionapp_logstream"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func azure functionapp logstream`

[← `func azure functionapp`](<11_func_azure_functionapp.md>) · [`func azure functionapp publish` →](<13_func_azure_functionapp_publish.md>) · section 12/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connects the local command prompt to streaming logs for the function app in Azure.

```command
func azure functionapp logstream <APP_NAME>
```

The default timeout for the connection is 2 hours. Change the timeout by adding an app setting named [SCM_LOGSTREAM_TIMEOUT](<../functions_app_settings/_index.md>), with a timeout value in seconds. Not yet supported for Linux in a [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) or [Consumption](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) plan. For these apps, use the `--browser` option to view logs in the portal.

The `func azure functionapp logstream` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--browser`** | Open Azure Application Insights Live Stream for the function app in the default browser. |

For more information, see [Enable streaming execution logs in Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/streaming_logs.md>).
