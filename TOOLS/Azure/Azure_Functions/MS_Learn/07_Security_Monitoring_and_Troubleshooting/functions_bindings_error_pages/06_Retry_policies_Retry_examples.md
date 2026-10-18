---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/06_Retry_policies_Retry_examples"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries - Retry policies - Retry examples

[← Retry policies - Maximum retry counts](<05_Retry_policies_Maximum_retry_count.md>) · [Binding error codes →](<07_Binding_error_codes.md>) · section 6/7 of [Azure Functions error handling and retries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Examples are provided for both fixed delay and exponential backoff strategies. To see examples for a specific strategy, you must first select that strategy on the previous tab.

**Isolated worker model**

Function-level retries are supported with the following NuGet packages:

- [Azure.Functions.Sdk](https://www.nuget.org/packages/Azure.Functions.Sdk) version 1.0.0 and later
- [Microsoft.Azure.Functions.Worker.Extensions.EventHubs](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.EventHubs) version 5.2.0 and later
- [Microsoft.Azure.Functions.Worker.Extensions.Kafka](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Kafka) version 3.8.0 and later
- [Microsoft.Azure.Functions.Worker.Extensions.Timer](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Timer) version 4.2.0 and later

|Property  | Description |
|---------|-------------|
|`MaxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`DelayInterval`|The delay used between retries. Specify it as a string with the format `HH:mm:ss`.|

**In-process model**

Retries require NuGet package [Microsoft.Azure.WebJobs](https://www.nuget.org/packages/Microsoft.Azure.WebJobs) version 3.0.23 or later.

```csharp
[FunctionName("EventHubTrigger")]
[FixedDelayRetry(5, "00:00:10")]
public static async Task Run([EventHubTrigger("myHub", Connection = "EventHubConnection")] EventData[] events, ILogger log)
{
// ...
}
```

|Property  | Description |
|---------|-------------|
|`MaxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`DelayInterval`|The delay used between retries. Specify it as a string with the format `HH:mm:ss`.|

**Isolated worker model**

Function-level retries are supported with the following NuGet packages:

- [Azure.Functions.Sdk](https://www.nuget.org/packages/Azure.Functions.Sdk) version 1.0.0 or later
- [Microsoft.Azure.Functions.Worker.Extensions.EventHubs](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.EventHubs) version 5.2.0 or later
- [Microsoft.Azure.Functions.Worker.Extensions.Kafka](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Kafka) version 3.8.0 or later
- [Microsoft.Azure.Functions.Worker.Extensions.Timer](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Timer) version 4.2.0 or later

**In-process model**

Retries require NuGet package [Microsoft.Azure.WebJobs](https://www.nuget.org/packages/Microsoft.Azure.WebJobs) version 3.0.23 or later.

```csharp
[FunctionName("EventHubTrigger")]
[ExponentialBackoffRetry(5, "00:00:04", "00:15:00")]
public static async Task Run([EventHubTrigger("myHub", Connection = "EventHubConnection")] EventData[] events, ILogger log)
{
// ...
}
```

|Property  | Description |
|---------|-------------|
|`MaxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`MinimumInterval`|The minimum retry delay. Specify it as a string with the format `HH:mm:ss`.|
|`MaximumInterval`|The maximum retry delay. Specify it as a string with the format `HH:mm:ss`.|

---

Here's an example of a retry policy defined in the `function.json` file:

**Fixed delay**

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "fixedDelay",
        "maxRetryCount": 4,
        "delayInterval": "00:00:10"
    }
}
```

**Exponential backoff**

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "exponentialBackoff",
        "maxRetryCount": 5,
        "minimumInterval": "00:00:10",
        "maximumInterval": "00:15:00"
    }
}
```

---

You can set these properties on retry policy definitions:

| Property  | Description |
|---------|-------------|
|`strategy`|Required. The retry strategy to use. Valid values are `fixedDelay` and `exponentialBackoff`.|
|`maxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`delayInterval`|The delay used between retries when you're using a `fixedDelay` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`minimumInterval`|The minimum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`maximumInterval`|The maximum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|

The way that you define the retry policy for the trigger depends on your Node.js version:

**Node.js v4**

Here's an example of a timer trigger function that uses a fixed-delay retry strategy:

**Node.js v3**

Here's an example of a fixed-delay retry policy defined in the `function.json` file:

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "fixedDelay",
        "maxRetryCount": 4,
        "delayInterval": "00:00:10"
    }
}
```

---

The way that you define the retry policy for the trigger depends on your Node.js version:

**Node.js v4**

Here's an example of a timer trigger function that uses a fixed-delay retry strategy:

**Node.js v3**

Here's an example of a fixed-delay retry policy defined in the `function.json` file:

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "fixedDelay",
        "maxRetryCount": 4,
        "delayInterval": "00:00:10"
    }
}
```

---

You can set these properties on retry policy definitions:

| Property  | Description |
|---------|-------------|
|`strategy`|Required. The retry strategy to use. Valid values are `fixedDelay` and `exponentialBackoff`.|
|`maxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`delayInterval`|The delay used between retries when you're using a `fixedDelay` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`minimumInterval`|The minimum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`maximumInterval`|The maximum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|

**Python v2 model**

Here's an example of a timer trigger function that uses a fixed-delay retry strategy:

**Python v2 model**

Here's an example of a timer trigger function that uses an exponential-backoff retry strategy:

**Python v1 model**

The retry policy is defined in the `function.json` file:

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "fixedDelay",
        "maxRetryCount": 4,
        "delayInterval": "00:00:10"
    }
}
```

Here's an example of a timer trigger function that uses a fixed-delay retry strategy:

```Python
import azure.functions
import logging

def main(mytimer: azure.functions.TimerRequest, context: azure.functions.Context) -> None:
    logging.info(f'Current retry count: {context.retry_context.retry_count}')

    if context.retry_context.retry_count == context.retry_context.max_retry_count:
        logging.warn(
            f"Max retries of {context.retry_context.max_retry_count} for "
            f"function {context.function_name} has been reached")

```

**Python v1 model**

Here's an example of an exponential-backoff retry policy defined in the `function.json` file:

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "exponentialBackoff",
        "maxRetryCount": 5,
        "minimumInterval": "00:00:10",
        "maximumInterval": "00:15:00"
    }
}
```

---

You can set these properties on retry policy definitions:

**Python v2 model**

|Property  | Description |
|---------|-------------|
|`strategy`|Required. The retry strategy to use. Valid values are `fixed_delay` and `exponential_backoff`.|
|`max_retry_count`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`delay_interval`|The delay used between retries when you're using a `fixed_delay` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`minimum_interval`|The minimum retry delay when you're using an `exponential_backoff` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`maximum_interval`|The maximum retry delay when you're using an `exponential_backoff` strategy. Specify it as a string with the format `HH:mm:ss`.|

**Python v1 model**

| Property  | Description |
|---------|-------------|
|`strategy`|Required. The retry strategy to use. Valid values are `fixedDelay` and `exponentialBackoff`.|
|`maxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`delayInterval`|The delay used between retries when you're using a `fixedDelay` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`minimumInterval`|The minimum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`maximumInterval`|The maximum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|

---

  

**Fixed delay**

```java
@FunctionName("TimerTriggerJava1")
@FixedDelayRetry(maxRetryCount = 4, delayInterval = "00:00:10")
public void run(
    @TimerTrigger(name = "timerInfo", schedule = "0 */5 * * * *") String timerInfo,
    final ExecutionContext context
) {
    context.getLogger().info("Java Timer trigger function executed at: " + LocalDateTime.now());
}
```

**Exponential backoff**

```java
@FunctionName("TimerTriggerJava1")
@ExponentialBackoffRetry(maxRetryCount = 5 , maximumInterval = "00:15:00", minimumInterval = "00:00:10")
public void run(
    @TimerTrigger(name = "timerInfo", schedule = "0 */5 * * * *") String timerInfo,
    final ExecutionContext context
) {
    context.getLogger().info("Java Timer trigger function executed at: " + LocalDateTime.now());
}
```

|Element  | Description |
|---------|-------------|
|`maxRetryCount`|Required. The maximum number of retries allowed per function execution. A value of `-1` means to retry indefinitely.|
|`delayInterval`|The delay used between retries when you're using a `fixedDelay` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`minimumInterval`|The minimum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|
|`maximumInterval`|The maximum retry delay when you're using an `exponentialBackoff` strategy. Specify it as a string with the format `HH:mm:ss`.|

---

In Go, configure retries when you register the function by using `sdk.WithRetry` and `sdk.RetryOptions`:

```go
minimumInterval := 10 * time.Second
maximumInterval := 15 * time.Minute

app.Timer("TimerTriggerGo", timerHandler,
    sdk.WithSchedule("0 */5 * * * *"),
    sdk.WithRetry(&sdk.RetryOptions{
        MaxRetryCount:   5,
        MinimumInterval: &minimumInterval,
        MaximumInterval: &maximumInterval,
        Strategy:        sdk.ExponentialBackoff,
    }),
)
```
