---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/04_Resource_detectors_and_semantic_co"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use OpenTelemetry with Azure Functions - Resource detectors and semantic conventions

[← Considerations for OpenTelemetry](<03_Considerations_for_OpenTelemetry.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Use OpenTelemetry with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - This article shows you how to enable export of application logs and traces from your function app using OpenTelemetry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, resource attributes describe the function app process and its environment. Span attributes describe a single invocation.

### Default behavior (no action required)

In Azure Functions on App Service, resource detectors typically populate common attributes automatically, including:

- `service.name` (defaults to the function app name)
- Azure cloud attributes such as `cloud.provider`, `cloud.region`, and `cloud.resource_id`

In most cases, these defaults are sufficient for correct Application Map grouping and Azure context.

### When to override `service.name` (Cloud Role Name)

Override only if you need a different, stable node name in Application Insights (Application Map grouping), for example to normalize naming across slots or environments.

Set `OTEL_SERVICE_NAME` to override the detected value:

```bash
export OTEL_SERVICE_NAME="my-function-app"
```

### Invocation span attributes (usually automatic)

You won’t have to set these manually unless you’re creating a custom invocation span.

- `faas.name` (function name)
- `faas.trigger` (for example `http`, `servicebus`, `eventhubs`)
- `faas.execution` (invocation/execution identifier)

> **Important**
> Function apps can host multiple functions in one process. Do not put function-specific values on the resource. Put per-invocation identity on spans.

> **Note**
> When running locally (Functions Core Tools) or in containerized/self-hosted environments where Azure metadata is unavailable, `service.name` may default to a generic value. Set `OTEL_SERVICE_NAME` locally to match production naming.
