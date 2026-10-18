---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/01_Enable_OpenTelemetry_in_the_Functi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use OpenTelemetry with Azure Functions - Enable OpenTelemetry in the Functions host + Configure application settings

[← overview](<_index.md>) · [Enable OpenTelemetry in your app →](<02_Enable_OpenTelemetry_in_your_app.md>) · section 1/5 of [Use OpenTelemetry with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - This article shows you how to enable export of application logs and traces from your function app using OpenTelemetry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Enable OpenTelemetry in the Functions host

When you enable OpenTelemetry output in the function app's `host.json` file, your host exports OpenTelemetry output regardless of the language stack used by your app.   

To enable OpenTelemetry output from the Functions host, update the [host.json file](<../../11_Reference/functions_host_json/_index.md>) in your code project to add a `"telemetryMode": "OpenTelemetry"` element to the root collection. With OpenTelemetry enabled, your host.json file might look like this:

```json
{
    "version": "2.0",
    "telemetryMode": "OpenTelemetry",
    ...
}
```

When you enable OpenTelemetry in the `host.json` file, the app's environment variables determine the endpoints for sending data based on which OpenTelemetry-supported application settings are available. 

Create specific application settings in your function app based on the OpenTelemetry output destination. When you provide connection settings for both Application Insights and an OpenTelemetry protocol (OTLP) exporter, OpenTelemetry data is sent to both endpoints.    

**Application Insights**

**[APPLICATIONINSIGHTS_CONNECTION_STRING](<../../11_Reference/functions_app_settings/_index.md>)**: the connection string for an Application Insights workspace. When this setting exists, OpenTelemetry data is sent to that workspace. Use the same setting to connect to Application Insights without OpenTelemetry enabled. If your app doesn't already have this setting, you might need to [Enable Application Insights integration](<../configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>). 

**[JAVA_APPLICATIONINSIGHTS_ENABLE_TELEMETRY](<../../11_Reference/functions_app_settings/_index.md>)**: set to `true` so that the Functions host allows the Java worker process to stream OpenTelemetry logs directly, which prevents duplicate host-level entries.
**[PYTHON_APPLICATIONINSIGHTS_ENABLE_TELEMETRY](<../../11_Reference/functions_app_settings/_index.md>)**: set to `true` so that the Functions host allows the Python worker process to stream OpenTelemetry logs directly, which prevents duplicate host-level entries.
For Go apps, this setting configures OpenTelemetry export from the Functions host to Application Insights. It doesn't configure the Go worker OpenTelemetry middleware, which exports worker telemetry by using OTLP settings. To send Go worker telemetry to Application Insights, route OTLP output through an OpenTelemetry Collector or another OpenTelemetry pipeline configured to export to Azure Monitor.

**OTLP Exporter**

Azure Functions supports exporting OpenTelemetry data to any OTLP-compliant endpoint. The specific environment variables you need to configure depend on your chosen observability provider (such as Datadog, New Relic, Grafana, or others). 

Most providers require:

**[OTEL_EXPORTER_OTLP_ENDPOINT](<../../11_Reference/functions_app_settings/_index.md>)**: the OTLP endpoint URL provided by your observability provider.

Many providers also require:

**[OTEL_EXPORTER_OTLP_HEADERS](<../../11_Reference/functions_app_settings/_index.md>)**: headers for authentication credentials like API keys.

**[PYTHON_ENABLE_OPENTELEMETRY](<../../11_Reference/functions_app_settings/_index.md>)**: set to `true` so that the Functions host allows the Python worker process to stream OpenTelemetry logs directly, which prevents duplicate host-level entries.
The Go worker OpenTelemetry middleware reads the standard `OTEL_EXPORTER_OTLP_*` settings when you register the middleware with its default configuration. You can also set `OTEL_SERVICE_NAME` to override the service name reported by the worker process.

Azure Functions supports any environment variables defined in the [OpenTelemetry SDK configuration documentation](https://opentelemetry.io/docs/languages/sdk-configuration/). However, the specific variables and values required vary by provider. Consult your observability provider's documentation for:

+ Required endpoint URLs and authentication methods
+ Recommended configuration settings
+ Provider-specific environment variables
+ Any additional setup steps

Add all required environment variables as application settings in your function app.

Remove the `APPLICATIONINSIGHTS_CONNECTION_STRING` setting, unless you also want OpenTelemetry output from the host sent to Application Insights. 

---
