---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/07_Logging"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Logging

[← Invocation context](<06_Invocation_context.md>) · [Track custom data →](<08_Track_custom_data.md>) · section 7/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, use `context.log()` to write logs. Azure Functions integrates with Azure Application Insights to better capture your function app logs. Application Insights, part of Azure Monitor, provides facilities for collection, visual rendering, and analysis of both application logs and your trace outputs. To learn more, see [monitoring Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>).

> **Note**
> If you use the alternative Node.js `console.log` method, the app-level logs are tracked but aren't associated with any specific function. Use `context` for logging instead of `console` so that all logs are associated with a specific function.

The following example writes a log at the default "information" level, including the invocation ID:

**JavaScript**

```javascript
context.log(`Something has happened. Invocation ID: "${context.invocationId}"`);
```

**TypeScript**

```typescript
context.log(`Something has happened. Invocation ID: "${context.invocationId}"`);
```

---

<a name="trace-levels"></a>

### Log levels

In addition to the default `context.log` method, use the following methods to write logs at specific levels:

| Method | Description |
| --- | --- |
| **`context.log.error()`** | Writes an error-level event to the logs. |
| **`context.log.warn()`** | Writes a warning-level event to the logs. |
| **`context.log.info()`** | Writes an information-level event to the logs. |
| **`context.log.verbose()`** | Writes a trace-level event to the logs. |

| Method | Description |
| --- | --- |
| **`context.trace()`** | Writes a trace-level event to the logs. |
| **`context.debug()`** | Writes a debug-level event to the logs. |
| **`context.info()`** | Writes an information-level event to the logs. |
| **`context.warn()`** | Writes a warning-level event to the logs. |
| **`context.error()`** | Writes an error-level event to the logs. |

<a name="configure-the-trace-level-for-logging"></a>

### Configure log level

Functions enables you to define the threshold level for tracking and viewing logs. To set the threshold, use the `logging.logLevel` property in the `host.json` file. This property lets you define a default level for all functions or a threshold for each individual function. For more information, see [How to configure monitoring for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/configure_monitoring/_index.md>).
