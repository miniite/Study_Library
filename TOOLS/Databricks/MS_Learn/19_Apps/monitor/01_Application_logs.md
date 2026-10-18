---
id: "TOOLS/Databricks/MS_Learn/19_Apps/monitor/01_Application_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logging and Monitoring for Databricks Apps - Application logs

[← overview](<_index.md>) · [Security monitoring with system tables →](<02_Security_monitoring_with_system_ta.md>) · section 1/4 of [Logging and Monitoring for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Monitor logs and audit events for your Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To make logs available in the Databricks Apps UI or through your app’s URL, your app must write output to `stdout` and `stderr`.

Access application logs in the following ways:

- **Apps UI**: Click the **Logs** tab for the app to view standard output and error. For details, see [View the details for a Databricks app](<../view_app_details.md>).
- **Direct URL**: Append `/logz` to your app URL.
  For example, if your app URL is `https://my-app-1234567890.my-instance.databricksapps.com`, logs are available at
  `https://my-app-1234567890.my-instance.databricksapps.com/logz`.

Note

Azure Databricks doesn't persist logs when app compute shuts down. For persistent logging, integrate with external logging services or write logs to Unity Catalog volumes or tables.

Log entries are grouped by source. In the **Logs** tab, use the **Source** filter to show or hide entries from each source:

- **App**: Standard output from your app.
- **System**: Platform messages about the app lifecycle, such as deployment and startup.
- **Build**: Output from installing dependencies and building your app.
- **HTTP**: HTTP access logs for requests served by your app. See [HTTP access logs](#apps-http-access-logs).

### HTTP access logs

Databricks Apps records an HTTP access log entry for each request served by your app. These entries appear under the **HTTP** source in the **Logs** tab and at the `/logz` URL, alongside your app's standard output and error.

Access logs capture both authenticated and unauthenticated requests, including requests that are rejected before they reach your app, such as requests that fail authorization. Because rejected requests are logged, you can audit failed authorization attempts as security events.

The following limits apply to what's logged:

- To protect sensitive data, query strings are removed from the request path, so tokens or other sensitive values passed as query parameters aren't logged.
- To reduce noise, platform-internal requests, such as authentication callbacks and health checks, are excluded.

Under heavy load, Azure Databricks might drop some access log entries. When entries are dropped, the log includes an inline message that reports the number of dropped entries.

**Log entry format**: Each entry uses the [Apache Combined Log Format](https://httpd.apache.org/docs/2.4/logs.html). The following is an example entry:

```
203.0.113.10 - jane.doe@example.com [23/Jul/2026:15:04:05 +0000] "GET /api/data HTTP/1.1" 200 1234 "https://apps.example.com/" "Mozilla/5.0"
```

Each entry contains the following fields, in order. Empty fields appear as a hyphen (`-`).

| Field | Example | Description |
| --- | --- | --- |
| Client IP | `203.0.113.10` | IP address of the client that made the request. |
| User | `jane.doe@example.com` | Authenticated user, or `-` for an unauthenticated request. |
| Timestamp | `[23/Jul/2026:15:04:05 +0000]` | Date and time the request was received. |
| Request line | `"GET /api/data HTTP/1.1"` | HTTP method, request path with the query string removed, and protocol. |
| Status code | `200` | HTTP response status code. |
| Response size | `1234` | Size of the response body, in bytes. |
| Referer | `"https://apps.example.com/"` | Value of the `Referer` request header. |
| User agent | `"Mozilla/5.0"` | Value of the `User-Agent` request header. |

### Integrate with external logging services

For persistent logging and advanced monitoring capabilities, use the following:

- **App telemetry (Beta)**: Collect traces, logs, and metrics directly to Unity Catalog tables. See [Configure telemetry for Databricks Apps](<../observability/_index.md>).
- **Application Performance Monitoring (APM) tools**: Use New Relic, Datadog, or similar application performance monitoring tools to collect and analyze logs, metrics, and traces.
- **Custom log persistence**: Write logs periodically to Unity Catalog volumes or tables for long-term storage and analysis.

See [Recommended logging practices](#recommended-logging-practices) for guidance on log formatting and content.

### Recommended logging practices

To integrate with external monitoring and real-time alerting systems:

- Format logs in JSON or other machine-parseable formats.
- Log security-relevant events with context:
  - Authentication and authorization events, including user identity and outcome
  - Data access details, such as catalog, schema, and table names
  - Security-related errors, such as invalid tokens, permission denials, and suspicious activity
- Forward logs to external systems. Integrate with APM or log aggregation tools to support real-time alerts, security incident response, usage and performance analytics, and correlation with Azure Databricks system logs.

### Security considerations for logging

Databricks apps are designed with the following built-in controls to prevent data exfiltration:

- **API-only access**: Apps can only access Azure Databricks resources through public Azure Databricks APIs. These APIs are auditable through system table logs.
- **Encrypted communication**: All API traffic is encrypted using TLS 1.2 or higher to ensure secure data transfer.
