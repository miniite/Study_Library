---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/05_Start_the_Functions_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Start the Functions runtime

[← Add a binding to your function](<04_Add_a_binding_to_your_function.md>) · [Run a local function →](<06_Run_a_local_function.md>) · section 5/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can run or debug the functions in your project, you need to start the Functions host from the root directory of your project. The host enables triggers for all functions in the project. Use this command to start the local runtime:

**Isolated worker model**

```console
func start
```

**In-process model**

```console
func start
```

> **Important**
> Starting with version 4.0.6517 of the Core Tools, in-process model projects must reference [version 4.5.0 or later of `Microsoft.NET.Sdk.Functions`](https://www.nuget.org/packages/Microsoft.NET.Sdk.Functions). If an earlier version is used, the `func start` command will error.

---

This command must be [run in a virtual environment](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).

When the Functions host starts, it outputs a list of functions in the project, including the URLs of any HTTP-triggered functions, like in this example:

<pre>
Found the following functions:
Host.Functions.MyHttpTrigger

Job host started
Http Function MyHttpTrigger: http://localhost:7071/api/MyHttpTrigger
</pre>

How your functions are loaded depends on your project configuration. To learn more, see [Registering a function](<../functions_reference_node/02_Building_your_function_app.md#building-your-function-app>). 

Keep in mind the following considerations when running your functions locally:

+ By default, authorization isn't enforced locally for HTTP endpoints. This means that all local HTTP requests are handled as `authLevel = "anonymous"`. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>). You can use the `--enableAuth` option to require authorization when running locally. For more information, see [`func start`](<../../11_Reference/functions_core_tools_reference/05_func_start.md#func-start>).

+ You can use the local Azurite emulator when locally running functions that require access to Azure Storage services (Queue Storage, Blob Storage, and Table Storage) without having to connect to these services in Azure. When using local emulation, make sure to start Azurite before starting the local host (func.exe). For more information, see [Local storage emulation](<../functions_develop_local/06_Local_storage_emulator.md#local-storage-emulator>).

+ You can use local Azurite emulation to meet the storage requirement of the Python v2 worker. 

+ You can trigger non-HTTP functions locally without connecting to a live service. For more information, see [Run a local function](<06_Run_a_local_function.md#run-a-local-function>).

+ When you include your Application Insights connection information in the *local.settings.json* file, local log data is written to the specific Application Insights instance. To keep local telemetry data separate from production data, consider using a separate Application Insights instance for development and testing.
