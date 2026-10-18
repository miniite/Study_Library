---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/monitor_functions_opentelemetry_distributed_t/05_Review_the_code_Distributed_tracin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing - Review the code - Distributed tracing flow

[← Review the code - Function implementation](<04_Review_the_code_Function_implement.md>) · [Deploy to Azure →](<06_Deploy_to_Azure.md>) · section 5/7 of [Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to implement OpenTelemetry distributed tracing across multiple function calls in your function app. See how to monitor function calls, track performance, and gain observability into your serverless applications using Application Insights integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This architecture creates a complete distributed tracing scenario, with this behavior:

1. **First HTTP function** receives an HTTP request and calls the second HTTP function
1. **Second HTTP function** responds and sends a message to Service Bus
1. **Service Bus trigger** processes the message with a delay to simulate processing work

Key aspects of the OpenTelemetry implementation:
+ **OpenTelemetry integration**: The `index.js` file configures OpenTelemetry with Azure Monitor exporters for traces and logs
+ **Function chaining**: The first function calls the second using axios with automatic trace propagation
+ **Service Bus integration**: The second function outputs to Service Bus using output bindings, which triggers the third function
+ **Managed identity**: All Service Bus connections use managed identity instead of connection strings
+ **Processing simulation**: The 5-second delay in the Service Bus trigger simulates message processing work

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-otel).  

+ **OpenTelemetry integration**: The `host.json` file enables OpenTelemetry with `"telemetryMode": "OpenTelemetry"`
+ **Function chaining**: The first function calls the second using HTTP requests, creating correlated traces
+ **Service Bus integration**: The second function outputs to Service Bus, which triggers the third function
+ **Anonymous authentication**: The HTTP functions use `auth_level=func.AuthLevel.ANONYMOUS`, so no function keys are required

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-python-azd-otel).

+ **OpenTelemetry integration**: The `index.ts` file configures OpenTelemetry with Azure Monitor exporters for traces and logs
+ **Function chaining**: The first function calls the second using axios with automatic trace propagation
+ **Service Bus integration**: The second function outputs to Service Bus using output bindings, which triggers the third function
+ **Managed identity**: All Service Bus connections use managed identity instead of connection strings
+ **Processing simulation**: The 5-second delay in the Service Bus trigger simulates message processing work

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-otel).  
+ **OpenTelemetry integration**: The `Program.cs` file configures OpenTelemetry with Azure Monitor exporter
+ **Function chaining**: The first function calls the second using HttpClient with OpenTelemetry instrumentation
+ **Service Bus integration**: The second function outputs to Service Bus using output bindings, which triggers the third function
+ **Managed identity**: All Service Bus connections use managed identity instead of connection strings
+ **.NET 8 Isolated Worker**: Uses the latest Azure Functions .NET Isolated Worker model for better performance and flexibility

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-otel).  
+ **OpenTelemetry integration**: The `host.json` file enables OpenTelemetry with `"telemetryMode": "OpenTelemetry"` and the OpenTelemetry Java agent is packaged with the deployment
+ **Function chaining**: The first function calls the second using Java's built-in HttpClient with manual trace context propagation
+ **Trace context propagation**: The `TraceContext` from `ExecutionContext` provides `traceparent` and `tracestate` headers for W3C trace context propagation
+ **Service Bus integration**: The second function outputs to Service Bus using output bindings, which triggers the third function

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-java-azd-otel).  
After you verify your functions locally, it's time to publish them to Azure.
