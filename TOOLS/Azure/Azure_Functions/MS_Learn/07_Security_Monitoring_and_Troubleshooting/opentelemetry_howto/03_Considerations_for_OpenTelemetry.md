---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/03_Considerations_for_OpenTelemetry"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use OpenTelemetry with Azure Functions - Considerations for OpenTelemetry

[← Enable OpenTelemetry in your app](<02_Enable_OpenTelemetry_in_your_app.md>) · [Resource detectors and semantic conventions →](<04_Resource_detectors_and_semantic_co.md>) · section 3/5 of [Use OpenTelemetry with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - This article shows you how to enable export of application logs and traces from your function app using OpenTelemetry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you export your data by using OpenTelemetry, keep these considerations in mind.

+ The Azure portal supports `Recent function invocation` traces only if the telemetry is sent to Azure Monitor.

+ When you configure the host to use OpenTelemetry, the Azure portal doesn't support log streaming.

+ If you set `telemetryMode` to `OpenTelemetry`, the configuration in the `logging.applicationInsights` section of host.json doesn't apply.
+ Custom spans automatically include all resource attributes and use the exporters configured in your app.

+ When your app runs outside Azure, including during local development, the resource detector sets the `service.name` attribute to `java-function-app` by default.

+ Use these Java Virtual Machine (JVM) flags to silence telemetry when running locally during unit tests:

    + `-Dotel.traces.exporter=none`
    + `-Dotel.metrics.exporter=none`
    + `-Dotel.logs.exporter=none`

* You don't need to manually register middleware; the Java worker autodiscovers `OpenTelemetryInvocationMiddleware`.
+ Use context-aware methods from the standard `log/slog` package, such as `slog.InfoContext` and `slog.ErrorContext`, to correlate structured logs with the current invocation and trace.

+ The Go worker OpenTelemetry middleware is opt-in. Apps that don't import and register `middleware/otelfunc` don't include OpenTelemetry packages in the compiled binary.

+ To temporarily disable the Go worker middleware without redeploying your app, set `AZURE_FUNCTIONS_WORKER_OPENTELEMETRY_DISABLED` to `true`.

+ For advanced configuration, you can configure custom OpenTelemetry providers, exporters, resource attributes, and propagators in code before registering the middleware.
