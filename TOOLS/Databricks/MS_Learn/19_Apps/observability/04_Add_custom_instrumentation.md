---
id: "TOOLS/Databricks/MS_Learn/19_Apps/observability/04_Add_custom_instrumentation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure telemetry for Databricks Apps - Add custom instrumentation

[← Query telemetry data](<03_Query_telemetry_data.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure telemetry for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Send Databricks app traces, logs, and metrics to Unity Catalog tables over OpenTelemetry. Covers setup, instrumentation, queries, limits, and pricing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add OpenTelemetry auto-instrumentation to generate custom traces, metrics, and logs. Update your `app.yaml` and dependency files as shown for your framework.

Important

Set `OTEL_TRACES_SAMPLER` to `always_on` so OpenTelemetry records every trace. Without it, the default parent-based sampler follows each incoming request's sampling decision and drops requests marked as not sampled, which leaves your `otel_spans` table incomplete or empty.

### Streamlit

Update `app.yaml`:

```yaml
command: ['opentelemetry-instrument', 'streamlit', 'run', 'app.py']
env:
  - name: OTEL_TRACES_SAMPLER
    value: 'always_on'
```

Update `requirements.txt`:

```
streamlit==1.38.0

# Auto-instrumentation
opentelemetry-distro
opentelemetry-exporter-otlp-proto-grpc

# Required for Streamlit
opentelemetry-instrumentation-tornado

# Host metrics (CPU, memory)
opentelemetry-instrumentation-system-metrics
```

### Dash

Update `app.yaml`:

```yaml
command: ['opentelemetry-instrument', 'python', 'app.py']
env:
  - name: OTEL_TRACES_SAMPLER
    value: 'always_on'
```

Update `requirements.txt`:

```
dash
dash-bootstrap-components
pandas
plotly
databricks-sql-connector
databricks-sdk
python-dotenv
dash-ag-grid
opentelemetry-distro[otlp]
opentelemetry-instrumentation-flask
opentelemetry-exporter-otlp-proto-grpc
```

### Flask

Update `app.yaml`:

```yaml
command: ['opentelemetry-instrument', 'flask', '--app', 'app.py', 'run', '--no-reload']
env:
  - name: OTEL_TRACES_SAMPLER
    value: 'always_on'
```

Update `requirements.txt`:

```
opentelemetry-distro
opentelemetry-exporter-otlp-proto-grpc
opentelemetry-instrumentation-flask
```

### FastAPI

Update `app.yaml`:

```yaml
command: ['opentelemetry-instrument', 'uvicorn', 'app:app', '--host', '0.0.0.0', '--port', '8000']
env:
  - name: OTEL_TRACES_SAMPLER
    value: 'always_on'
```

Update `requirements.txt`:

```
fastapi
uvicorn
opentelemetry-distro
opentelemetry-exporter-otlp-proto-grpc
opentelemetry-instrumentation-fastapi
```

### Node.js

Create an `otel.js` file:

```javascript
'use strict';

import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-proto';

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter(),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter(),
    exportIntervalMillis: 10000,
  }),
  instrumentations: [
    getNodeAutoInstrumentations({
      '@opentelemetry/instrumentation-fs': { enabled: false },
    }),
  ],
});

try {
  sdk.start();
} catch (e) {
  console.error('OTel SDK failed to start', e);
}

async function shutdown(signal) {
  const hasAppHandler = process.listenerCount(signal) > 0;

  try {
    await sdk.shutdown();
  } catch (e) {
    console.error('OTel SDK shutdown failed', e);
  }

  if (!hasAppHandler) {
    process.kill(process.pid, signal);
  }
}
process.once('SIGTERM', shutdown);
process.once('SIGINT', shutdown);
```

The handler attempts to flush pending telemetry on shutdown. If your app registers its own signal handler, coordinate SDK shutdown with that handler to ensure flushing finishes before the app exits, and make sure your handler exits the process when its cleanup completes. Otherwise, the process exits after the SDK shutdown attempt completes.

Update `package.json`:

```json
{
  "name": "nodejs-otel",
  "version": "0.1.0",
  "private": true,
  "main": "app.js",
  "scripts": {
    "start": "node -r ./otel.js app.js"
  },
  "dependencies": {
    "express": "^4.21.2",
    "morgan": "^1.10.0",
    "@opentelemetry/api": "^1.9.0",
    "@opentelemetry/sdk-node": "0.203.0",
    "@opentelemetry/auto-instrumentations-node": "0.67.3",
    "@opentelemetry/exporter-trace-otlp-proto": "0.203.0",
    "@opentelemetry/exporter-metrics-otlp-proto": "0.203.0",
    "@opentelemetry/sdk-metrics": "2.0.1"
  }
}
```

## Environment variables

When you enable app telemetry, Databricks automatically configures environment variables in your app runtime for the OTLP collector endpoint, export protocol, resource attributes, and batch processing. For the full list of OTel environment variables, see [App telemetry environment variables](<../system_env.md#otel-env>).

## Pricing

Telemetry ingestion is billed as Lakeflow Connect usage, because app telemetry writes to Unity Catalog tables through the Zerobus Ingest connector. This is separate from the compute charges for running the app itself.

Charges are billed against the "Automated Serverless" SKU. For rates, see the [Lakeflow Connect pricing page](https://www.databricks.com/product/pricing/lakeflow-connect).

To track what your telemetry ingestion costs, query the billable usage system table. For the filters that isolate Zerobus Ingest usage, see [Monitoring your usage](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-overview#monitoring-your-usage). To monitor the compute cost of the app itself, see [Monitor app costs](<../monitor/_index.md>).

## Limits and limitations

App telemetry uses the Zerobus Ingest connector to write data to Unity Catalog tables. All Zerobus Ingest connector limitations apply to app telemetry, including limits on record size, throughput, delivery guarantees, and target table requirements. See [Zerobus Ingest quotas](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-quotas).

In addition to Zerobus limits, app telemetry enforces a maximum log line size of 1 MB per log line.
