---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/08_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - Triggers and bindings

[← Getting started + Building your function app - Folder structure](<07_Getting_started_Building_your_func.md>) · [Getting started + Building your function app - SDK type bindings →](<09_Getting_started_Building_your_func.md>) · section 8/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions uses **triggers** to start function execution and **bindings** to connect your code to other services 
like storage, queues, and databases. In the Python v2 programming model, you declare bindings by using decorators.

Two main types of bindings exist:
- **Triggers** (input that starts the function)
- **Inputs and outputs** (extra data sources or destinations)

For more information about the available triggers and bindings, see [Triggers and Bindings in Azure Functions](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).

#### Example: Timer Trigger with Blob Input

This function:
- Triggers every 10 minutes
- Reads from a Blob by using [SDK Type Bindings](#sdk-type-bindings)
- Caches results and writes to a temporary file

```python
import azure.functions as func
import azurefunctions.extensions.bindings.blob as blob
import logging
import tempfile

CACHED_BLOB_DATA = None

app = func.FunctionApp()

@app.function_name(name="TimerTriggerWithBlob")
@app.schedule(schedule="0 */10 * * * *", arg_name="mytimer")
@app.blob_input(arg_name="client",
                path="PATH/TO/BLOB",
                connection="BLOB_CONNECTION_SETTING")
def timer_trigger_with_blob(mytimer: func.TimerRequest,
                            client: blob.BlobClient,
                            context: func.Context) -> None:
    global CACHED_BLOB_DATA
    if CACHED_BLOB_DATA is None:
        # Download blob and save as a global variable
        CACHED_BLOB_DATA = client.download_blob().readall()

        # Create temp file prefix
        my_prefix = context.invocation_id
        temp_file = tempfile.NamedTemporaryFile(prefix=my_prefix)
        temp_file.write(CACHED_BLOB_DATA)
        logging.info(f"Cached data written to {temp_file.name}")
```
#### Key concepts
- Use SDK type bindings to work with rich types. For more information, see [SDK type bindings](#sdk-type-bindings).
- You can use global variables to cache expensive computations, but their state isn't guaranteed to persist across function executions.
- Temporary files are stored in `tmp/` and aren't guaranteed to persist across invocations or scale-out instances.
- You can access the invocation context of a function through the [Context class](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.context).

#### Example: HTTP Trigger with Cosmos DB Input and Event Hub Output

This function:
- Triggers on an HTTP request
- Reads from a Cosmos DB
- Writes to an Event Hub output
- Returns an HTTP response

```json
// function.json
{
  "scriptFile": "__init__.py",
  "entryPoint": "main",
  "bindings": [
    {
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": ["get", "post"],
      "route": "file"
    },
    {
      "type": "http",
      "direction": "out",
      "name": "$return"
    },
    {
      "type": "cosmosDB",
      "direction": "in",
      "name": "documents",
      "databaseName": "test",
      "containerName": "items",
      "id": "cosmosdb-input-test",
      "connection": "COSMOSDB_CONNECTION_SETTING"
    },
    {
      "type": "eventHub",
      "direction": "out",
      "name": "event",
      "eventHubName": "my-test-eventhub",
      "connection": "EVENTHUB_CONNECTION_SETTING"
    }
  ]
}

```

**Key concepts**
- Each function has a single trigger, but it can have multiple bindings.
- Add inputs by specifying the `direction` as "in" in `function.json`. Outputs have a `direction` of `out`.
- You can access request details through the `HttpRequest` object and construct a custom `HttpResponse` with headers, status code, and body.

#### Key concepts
- Use `@route()` or trigger-specific decorators (`@timer_trigger`, `@queue_trigger`, and others) to define how your function is invoked.
- Add inputs by using decorators like `@blob_input`, `@queue_input`, and others.
- Outputs can be:
   - Returned directly (if only one output)
   - Assigned by using `Out` bindings and the `.set()` method for multiple outputs.
- You can access request details through the `HttpRequest` object and construct a custom `HttpResponse` with headers, status code, and body.
