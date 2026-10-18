---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/06_Invocation_context"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Invocation context

[← Triggers and bindings](<05_Triggers_and_bindings.md>) · [Logging →](<07_Logging.md>) · section 6/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each invocation of your function receives an invocation `context` object. Use this object to read inputs, set outputs, write to logs, and access various metadata. In the v3 model, you always pass the context object as the first argument to your handler.

The `context` object includes the following properties:

| Property | Description |
| --- | --- |
| **`invocationId`** | The ID of the current function invocation. |
| **`executionContext`** | See [execution context](#contextexecutioncontext). |
| **`bindings`** | See [bindings](#contextbindings). |
| **`bindingData`** | Metadata about the trigger input for this invocation, excluding the value itself. For example, an [event hub trigger](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>) has an `enqueuedTimeUtc` property. |
| **`traceContext`** | The context for distributed tracing. For more information, see [`Trace Context`](https://www.w3.org/TR/trace-context/). |
| **`bindingDefinitions`** | The configuration of your inputs and outputs, as defined in `function.json`. |
| **`req`** | See [HTTP request](#http-request). |
| **`res`** | See [HTTP response](#http-response). |

### context.executionContext

The `context.executionContext` object has the following properties:

| Property | Description |
| --- | --- |
| **`invocationId`** | The ID of the current function invocation. |
| **`functionName`** | The name of the function that you're invoking. The name of the folder containing the `function.json` file determines the name of the function. |
| **`functionDirectory`** | The folder containing the `function.json` file. |
| **`retryContext`** | See [retry context](#contextexecutioncontextretrycontext). |

#### context.executionContext.retryContext

The `context.executionContext.retryContext` object has the following properties:

| Property | Description |
| --- | --- |
| **`retryCount`** | A number representing the current retry attempt. |
| **`maxRetryCount`** | Maximum number of times an execution is retried. A value of `-1` means to retry indefinitely. |
| **`exception`** | Exception that caused the retry. |

<a name="contextbindings-property"></a>

### context.bindings

Use the `context.bindings` object to read inputs or set outputs. The following example is a [storage queue trigger](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue_trigger/_index.md>) that uses `context.bindings` to copy a [storage blob input](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_input/_index.md>) to a [storage blob output](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_output/_index.md>). The queue message's content replaces `{queueTrigger}` as the file name to be copied, with the help of a [binding expression](<../../05_Triggers_and_Bindings/functions_bindings_expressions_patterns/_index.md>).

```json
{
    "name": "myQueueItem",
    "type": "queueTrigger",
    "direction": "in",
    "connection": "storage_APPSETTING",
    "queueName": "helloworldqueue"
},
{
    "name": "myInput",
    "type": "blob",
    "direction": "in",
    "connection": "storage_APPSETTING",
    "path": "helloworld/{queueTrigger}"
},
{
    "name": "myOutput",
    "type": "blob",
    "direction": "out",
    "connection": "storage_APPSETTING",
    "path": "helloworld/{queueTrigger}-copy"
}
```

**JavaScript**

```javascript
module.exports = async function (context, myQueueItem) {
  const blobValue = context.bindings.myInput;
  context.bindings.myOutput = blobValue;
};
```

**TypeScript**

```typescript
import { AzureFunction, Context } from "@azure/functions";

const queueTrigger1: AzureFunction = async function (
  context: Context,
  myQueueItem: string
): Promise<void> {
  const blobValue = context.bindings.myInput;
  context.bindings.myOutput = blobValue;
};

export default queueTrigger1;
```

---

<a name="contextdone-method"></a>

### context.done

The `context.done` method is deprecated. Before Azure Functions supported async functions, you signaled your function was done by calling `context.done()`:

**JavaScript**

```javascript
module.exports = function (context, request) {
  context.log("this pattern is now deprecated");
  context.done();
};
```

**TypeScript**

```typescript
import { AzureFunction, Context, HttpRequest } from "@azure/functions";

const httpTrigger: AzureFunction = function (
  context: Context,
  request: HttpRequest
): void {
  context.log("this pattern is now deprecated");
  context.done();
};

export default httpTrigger;
```

---

Remove the call to `context.done()`. Mark your function as async so that it returns a promise (even if you don't `await` anything). As soon as your function finishes (in other words, the returned promise resolves), the v3 model knows your function is done.

**JavaScript**

```javascript
module.exports = async function (context, request) {
  context.log("you don't need context.done or an awaited call");
};
```

**TypeScript**

```typescript
import { AzureFunction, Context, HttpRequest } from "@azure/functions";

const httpTrigger: AzureFunction = async function (
  context: Context,
  request: HttpRequest
): Promise<void> {
  context.log("you don't need context.done or an awaited call");
};

export default httpTrigger;
```

---

Each invocation of your function receives an invocation `context` object. This object contains information about your invocation and methods for logging. In the v4 model, you typically pass the `context` object as the second argument to your handler.

The `InvocationContext` class includes the following properties:

| Property | Description |
| --- | --- |
| **`invocationId`** | The ID of the current function invocation. |
| **`functionName`** | The name of the function. |
| **`extraInputs`** | Used to get the values of extra inputs. For more information, see [extra inputs and outputs](#extra-inputs-and-outputs). |
| **`extraOutputs`** | Used to set the values of extra outputs. For more information, see [extra inputs and outputs](#extra-inputs-and-outputs). |
| **`retryContext`** | See [retry context](#retry-context). |
| **`traceContext`** | The context for distributed tracing. For more information, see [`Trace Context`](https://www.w3.org/TR/trace-context/). |
| **`triggerMetadata`** | Metadata about the trigger input for this invocation, not including the value itself. For example, an [event hub trigger](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>) has an `enqueuedTimeUtc` property. |
| **`options`** | The options used when registering the function, after they're validated and defaults are explicitly specified. |

### Retry context

The `retryContext` object has the following properties:

| Property | Description |
| --- | --- |
| **`retryCount`** | A number representing the current retry attempt. |
| **`maxRetryCount`** | Maximum number of times an execution is retried. A value of `-1` means to retry indefinitely. |
| **`exception`** | Exception that caused the retry. |

For more information, see [`retry-policies`](<../../07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/03_Retry_policies.md#retry-policies>).

<a name="contextlog-method"></a>
<a name="write-trace-output-to-logs"></a>
