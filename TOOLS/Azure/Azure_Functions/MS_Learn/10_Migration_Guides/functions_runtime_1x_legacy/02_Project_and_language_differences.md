---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/02_Project_and_language_differences"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Project and language differences

[← Runtime 1.x scope](<01_Runtime_1_x_scope.md>) · [Monitor runtime 1.x apps with Application Insights →](<03_Monitor_runtime_1_x_apps_with_Appl.md>) · section 2/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runtime 1.x C# class library projects targeted .NET Framework and used the 1.x version of the `Microsoft.NET.Sdk.Functions` package. They could use `TraceWriter` for logging. For the current C# project model and migration considerations, see the [.NET class library developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library) and the [runtime 1.x migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4).

### C# class library projects

The following example shows the relevant parts of a runtime 1.x project file:

```xml
<PropertyGroup>
  <TargetFramework>net48</TargetFramework>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Microsoft.NET.Sdk.Functions" Version="1.0.24" />
</ItemGroup>
```

The `Microsoft.NET.Sdk.Functions` package dependencies include triggers and bindings. A 1.x project refers to 1.x triggers and bindings because they target .NET Framework. The package also depends on `Newtonsoft.Json` and indirectly on `WindowsAzure.Storage`. These dependencies ensure that the project uses versions compatible with the targeted Functions runtime. For example, the Functions runtime that targets .NET Framework 4.6.1 is compatible with `Newtonsoft.Json` 9.0.1, not version 11.

Runtime 1.x used `TraceWriter` for Application Insights logging. `TraceWriter` doesn't support structured logging.

The following example creates a `TelemetryClient` and uses `TrackEvent`, `TrackMetric`, and `TrackDependency` to record custom telemetry. It also uses the function execution context to correlate the custom telemetry with the current invocation.

#### Custom telemetry example

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.ApplicationInsights;
using Microsoft.ApplicationInsights.DataContracts;
using Microsoft.ApplicationInsights.Extensibility;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.Extensions.Logging;

namespace functionapp0915
{
	public static class HttpTrigger2
	{
		private static string key = TelemetryConfiguration.Active.InstrumentationKey =
			Environment.GetEnvironmentVariable(
				"APPINSIGHTS_INSTRUMENTATIONKEY", EnvironmentVariableTarget.Process);

		private static TelemetryClient telemetryClient =
			new TelemetryClient() { InstrumentationKey = key };

		[FunctionName("HttpTrigger2")]
		public static async Task<HttpResponseMessage> Run(
			[HttpTrigger(AuthorizationLevel.Anonymous, "get", "post", Route = null)]
			HttpRequestMessage req, ExecutionContext context, ILogger log)
		{
			log.LogInformation("C# HTTP trigger function processed a request.");
			DateTime start = DateTime.UtcNow;
			string name = req.GetQueryNameValuePairs()
				.FirstOrDefault(q => string.Compare(q.Key, "name", true) == 0)
				.Value;
			dynamic data = await req.Content.ReadAsAsync<object>();
			name = name ?? data?.name;

			var evt = new EventTelemetry("Function called");
			UpdateTelemetryContext(evt.Context, context, name);
			telemetryClient.TrackEvent(evt);

			var metric = new MetricTelemetry("Test Metric", DateTime.Now.Millisecond);
			UpdateTelemetryContext(metric.Context, context, name);
			telemetryClient.TrackMetric(metric);

			var dependency = new DependencyTelemetry
			{
				Name = "GET api/planets/1/",
				Target = "swapi.co",
				Data = "https://swapi.co/api/planets/1/",
				Timestamp = start,
				Duration = DateTime.UtcNow - start,
				Success = true
			};
			UpdateTelemetryContext(dependency.Context, context, name);
			telemetryClient.TrackDependency(dependency);
		}

		private static void UpdateTelemetryContext(
			TelemetryContext context,
			ExecutionContext functionContext,
			string userName)
		{
			context.Operation.Id = functionContext.InvocationId.ToString();
			context.Operation.ParentId = functionContext.InvocationId.ToString();
			context.Operation.Name = functionContext.FunctionName;
			context.User.Id = userName;
		}
	}
}
```

Runtime 1.x also supported C# script (`.csx`) and JavaScript functions. C# script isn't specific to runtime 1.x, so use the [C# script developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp) for general script guidance. Use the migration guide for runtime-specific changes.

For examples of the earlier C# syntax, see the [runtime 1.x function templates](https://github.com/Azure/azure-functions-templates/tree/v1.x/Functions.Templates/Templates).

### C# script assemblies and packages

In runtime 1.x C# script functions, you could reference the following assemblies by simple name:

- `Newtonsoft.Json`
- `Microsoft.WindowsAzure.Storage`
- `Microsoft.ServiceBus`
- `Microsoft.AspNet.WebHooks.Receivers`
- `Microsoft.AspNet.WebHooks.Common`

Runtime 1.x used a *project.json* file to define dependencies. The following example adds the `Microsoft.ProjectOxford.Face` NuGet package:

```json
{
	"frameworks": {
		"net46": {
			"dependencies": {
				"Microsoft.ProjectOxford.Face": "1.1.0"
			}
		}
	}
}
```

Extension bundles aren't supported by runtime 1.x. To use a custom NuGet feed, specify the feed in a *NuGet.Config* file in the function app root folder. For more information, see [Configuring NuGet behavior](https://learn.microsoft.com/en-us/nuget/consume-packages/configuring-nuget-behavior).

## Local development with Core Tools 1.x

Version 1.x of Azure Functions Core Tools is paired with runtime 1.x and runs only on Windows. To start the runtime, you ran `func host start`. For current local development guidance, see [Develop Azure Functions locally using Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local).

Visual Studio stored runtime 1.x Core Tools versions in `%USERPROFILE%\AppData\Local\Azure.Functions.Cli` and used the latest version stored there. You could see the selected version in the console output when running the project:

```output
[3/1/2018 9:59:53 AM] Starting Host (HostId=contoso2-1518597420, Version=2.0.11353.0, ProcessId=22020, Debug=False, Attempt=0, FunctionsExtensionVersion=)
```

## Runtime 1.x host.json reference

The *host.json* schema and settings changed after runtime 1.x. See the [runtime 1.x host.json reference](<../../11_Reference/functions_host_json_v1/_index.md>) when reviewing an existing configuration, and compare it with the [current host.json reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json) during migration.
