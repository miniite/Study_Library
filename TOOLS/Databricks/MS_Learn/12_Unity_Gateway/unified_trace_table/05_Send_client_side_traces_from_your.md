---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/05_Send_client_side_traces_from_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Send client-side traces from your application

[← Consume the unified trace table](<04_Consume_the_unified_trace_table.md>) · [Trace Claude requests →](<06_Trace_Claude_requests.md>) · section 5/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your applications can send client-side OpenTelemetry spans to Unity Gateway through its OTLP ingestion endpoint, from any OpenTelemetry SDK. The Claude SDK also has built-in support for tracing its API requests. Application spans land in the same unified trace table as gateway request spans (`<catalog>.<schema>.<table_name>`, chosen at setup), so you monitor what your application did and what the gateway served in one place.

Important

Client-side span ingestion is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and is enabled per workspace. To enable it for your workspace, contact your Azure Databricks account team.

### Requirements

- The unified trace table is set up for your workspace. See [Enable the unified trace table](#enable-the-unified-trace-table).
- Client-side span ingestion is enabled for your workspace.
- A Azure Databricks token, for example a personal access token. Ingested spans are attributed to the token's principal. Identity attributes in the payload, such as `enduser.id`, are ignored.
- The token's principal has access to the workspace. Requests are rejected otherwise.

### Send spans with an OpenTelemetry SDK

Point an OTLP exporter at `https://<workspace-url>/ai-gateway/otel/v1/traces`. The endpoint accepts OTLP over HTTP with binary protobuf encoding (`http/protobuf`) only. JSON and gRPC are not supported. Send the payload uncompressed: don't enable compression on the exporter (for example, leave `OTEL_EXPORTER_OTLP_COMPRESSION` unset).

The following examples send spans from any application:

#### Python

1. Install the OpenTelemetry SDK and OTLP exporter packages: `opentelemetry-sdk` and `opentelemetry-exporter-otlp-proto-http`.
2. Register a tracer provider with an OTLP span exporter pointed at the ingest endpoint:

   ```python
   import os

   from opentelemetry import trace
   from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
   from opentelemetry.sdk.resources import Resource
   from opentelemetry.sdk.trace import TracerProvider
   from opentelemetry.sdk.trace.export import BatchSpanProcessor

   DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

   # service.name becomes the service_name of these spans in the trace table.
   provider = TracerProvider(
       resource=Resource.create({"service.name": "<your-application-name>"})
   )
   exporter = OTLPSpanExporter(
       endpoint="https://<workspace-url>/ai-gateway/otel/v1/traces",
       headers={"Authorization": f"Bearer {DATABRICKS_TOKEN}"},
   )
   provider.add_span_processor(BatchSpanProcessor(exporter))
   trace.set_tracer_provider(provider)
   ```
3. Create spans in your application code:

   ```python
   tracer = trace.get_tracer(__name__)

   with tracer.start_as_current_span("<span-name>"):
       # Your application code
       ...
   ```

`BatchSpanProcessor` exports spans asynchronously. In short-lived scripts, call `provider.shutdown()` (or `provider.force_flush()`) before the process exits so that buffered spans are sent.

#### TypeScript

1. Install the OpenTelemetry SDK and OTLP exporter packages: `npm install @opentelemetry/api @opentelemetry/sdk-trace-node @opentelemetry/exporter-trace-otlp-proto @opentelemetry/resources`.
2. Register a tracer provider with an OTLP span exporter pointed at the ingest endpoint:

   ```typescript
   import { trace } from '@opentelemetry/api';
   import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto';
   import { resourceFromAttributes } from '@opentelemetry/resources';
   import { BatchSpanProcessor, NodeTracerProvider } from '@opentelemetry/sdk-trace-node';

   // service.name becomes the service_name of these spans in the trace table.
   const provider = new NodeTracerProvider({
     resource: resourceFromAttributes({ 'service.name': '<your-application-name>' }),
     spanProcessors: [
       new BatchSpanProcessor(
         new OTLPTraceExporter({
           url: 'https://<workspace-url>/ai-gateway/otel/v1/traces',
           headers: { Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}` },
         }),
       ),
     ],
   });
   provider.register();
   ```
3. Create spans in your application code:

   ```typescript
   const tracer = trace.getTracer('<your-application-name>');

   tracer.startActiveSpan('<span-name>', (span) => {
     // Your application code
     span.end();
   });
   ```

`BatchSpanProcessor` exports spans asynchronously. In short-lived scripts, call `await provider.shutdown()` before the process exits so that buffered spans are sent.

To configure the exporter without code, use the standard OpenTelemetry exporter environment variables. OpenTelemetry SDKs that implement the OTLP exporter specification read them, for example when you create `OTLPSpanExporter()` in Python without arguments. The header value is percent-encoded, so the space after `Bearer` is written as `%20`:

```bash
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="https://<workspace-url>/ai-gateway/otel/v1/traces"
export OTEL_EXPORTER_OTLP_TRACES_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_TRACES_HEADERS="Authorization=Bearer%20<token>"
export OTEL_SERVICE_NAME="<your-application-name>"
```

Keep the following behavior in mind:

- Set the `service.name` resource attribute on every tracer provider. Spans without it appear in the trace table under `unknown_external_service`.
- Spans must have a 16-byte trace ID, 8-byte span and parent span IDs, and a start time. Spans that fail validation are rejected and counted in the response's `partial_success` field.

### Correlate client-side and gateway traces

When your application propagates W3C trace context (the `traceparent` header) on its requests to Unity Gateway, the gateway's request spans join the propagated trace context, so they can appear in the same trace as your application's spans. With a generic OpenTelemetry SDK, propagate the context by using OpenTelemetry instrumentation for your HTTP client or by injecting the context into the request headers. W3C TraceContext is the default propagator.

Gateway trace linking is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and is enabled per workspace, separately from client-side span ingestion. To enable it for your workspace, contact your Azure Databricks account team. When trace linking is enabled, the gateway adopts the incoming trace context for Unity Catalog model services and MCP requests. The gateway doesn't forward trace context to the upstream model provider.

### Response behavior and limits

- The endpoint returns an OTLP `ExportTraceServiceResponse`. HTTP 200 means the batch was accepted for delivery, not that the spans are durably stored. Writes are asynchronous.
- Rejected spans, for example spans with malformed IDs or spans sent before tracing is enabled for the workspace, are reported in the response's `partial_success` field. Inspect `partial_success` instead of retrying entire batches.
- The endpoint returns HTTP 404 if client-side span ingestion is not enabled for the workspace, HTTP 403 if the token's principal does not have access to the workspace, and HTTP 400 if the request body is not valid OTLP protobuf, for example a JSON or compressed body.
- The endpoint accepts up to 32 MiB per request and 100 requests per second per organization. String attribute values over 3 MiB (3,145,728 bytes) are truncated. Array and map attributes are not truncated, and spans that exceed the record size limit can be dropped. See [Limitations](#limitations).
