---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/03_Monitor_runtime_1_x_apps_with_Appl"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Monitor runtime 1.x apps with Application Insights

[← Project and language differences](<02_Project_and_language_differences.md>) · [Bindings included in runtime 1.x →](<04_Bindings_included_in_runtime_1_x.md>) · section 3/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runtime 1.x uses the following Application Insights log categories:

| Category | Table | Description |
| --- | --- | --- |
| `Function` | **traces** | User-generated logs, which can be any log level. |
| `Host.Aggregator` | **customMetrics** | Counts and averages of function invocations over a configurable period. The default is 30 seconds or 1,000 results, whichever comes first. These logs are written at the `Information` level. |
| `Host.Executor` | **traces** | Function started and completed logs. Successful runs use `Information`, exceptions use `Error`, and conditions such as poison-queue messages use `Warning`. |
| `Host.Results` | **requests** | Success or failure of function executions. These logs are written at the `Information` level. |

### Configure log levels

Runtime 1.x configures log levels under `logger.categoryFilter` in *host.json*:

```json
{
	"logger": {
		"categoryFilter": {
			"defaultLevel": "Warning",
			"categoryLevels": {
				"Host.Results": "Information",
				"Host.Aggregator": "Trace",
				"Function": "Information"
			}
		}
	}
}
```

When multiple category names start with the same string, the more specific category is matched first. The following example logs everything except `Host.Aggregator` at the `Error` level:

```json
{
	"logger": {
		"categoryFilter": {
			"defaultLevel": "Information",
			"categoryLevels": {
				"Host": "Error",
				"Function": "Error",
				"Host.Aggregator": "Information"
			}
		}
	}
}
```

### Configure sampling

The default maximum telemetry rate is five items per second. Runtime 1.x configures sampling under `applicationInsights.sampling`:

```json
{
	"applicationInsights": {
		"sampling": {
			"isEnabled": true,
			"maxTelemetryItemsPerSecond": 5
		}
	}
}
```

The following example combines category filtering and sampling:

```json
{
	"logger": {
		"categoryFilter": {
			"defaultLevel": "Warning",
			"categoryLevels": {
				"Function": "Error",
				"Host.Aggregator": "Error",
				"Host.Results": "Information",
				"Host.Executor": "Warning"
			}
		}
	},
	"applicationInsights": {
		"sampling": {
			"isEnabled": true,
			"maxTelemetryItemsPerSecond": 5
		}
	}
}
```

Runtime 1.x doesn't support configuration per function.

### Application Insights capabilities

Runtime 1.x automatically collected requests, exceptions, and performance counters. It didn't automatically collect HTTP, Service Bus, Event Hubs, or SQL dependencies. It supported QuickPulse/Live Metrics without a secure control channel and supported sampling, but it didn't support heartbeats, Service Bus or Event Hubs correlation, or fully configurable telemetry collection.

## Unsupported features and behavior in runtime 1.x

- Retry policies aren't supported.
- Dynamic scale monitoring of virtual network triggers isn't supported.
- On Premium and Dedicated plans, the default function execution timeout is unbounded. On the Consumption plan, the default timeout is five minutes and the maximum is 10 minutes.
- A function app that uses a remote deployment package can't run without an Azure Files share.
