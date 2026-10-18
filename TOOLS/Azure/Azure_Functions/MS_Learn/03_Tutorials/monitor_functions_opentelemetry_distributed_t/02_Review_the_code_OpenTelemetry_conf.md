---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/monitor_functions_opentelemetry_distributed_t/02_Review_the_code_OpenTelemetry_conf"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing - Review the code - OpenTelemetry configuration

[← Prerequisites + Initialize the project](<01_Prerequisites_Initialize_the_proje.md>) · [Review the code - Dependencies for OpenTelemetry →](<03_Review_the_code_Dependencies_for_O.md>) · section 2/7 of [Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to implement OpenTelemetry distributed tracing across multiple function calls in your function app. See how to monitor function calls, track performance, and gain observability into your serverless applications using Application Insights integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `src/otel-sample/host.json` file enables OpenTelemetry for the Functions host:

```json
{
  "version": "2.0",
  "telemetryMode": "OpenTelemetry",
  "extensions": {
    "serviceBus": {
        "maxConcurrentCalls": 10
    }
  },
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 5.0.0)"
  }
}
```

The key setting `"telemetryMode": "OpenTelemetry"` enables distributed tracing across function calls.
The `host.json` file enables OpenTelemetry for the Functions host:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 5.0.0)"
  },
  "telemetryMode": "OpenTelemetry"
}
```

The key setting `"telemetryMode": "OpenTelemetry"` enables distributed tracing across function calls.
The `src/OTelSample/host.json` file enables OpenTelemetry for the Functions host:

```json
{
  "version": "2.0",
  "telemetryMode": "OpenTelemetry",
  "logging": {
    "OpenTelemetry": {
      "logLevel": {
        "Host.General": "Warning"
      }
    }
  }
}
```

The key setting `"telemetryMode": "OpenTelemetry"` enables distributed tracing across function calls.
