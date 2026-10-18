---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/02_Enable_OpenTelemetry_in_your_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use OpenTelemetry with Azure Functions - Enable OpenTelemetry in your app

[← Enable OpenTelemetry in the Functions host + Configure application settings](<01_Enable_OpenTelemetry_in_the_Functi.md>) · [Considerations for OpenTelemetry →](<03_Considerations_for_OpenTelemetry.md>) · section 2/5 of [Use OpenTelemetry with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - This article shows you how to enable export of application logs and traces from your function app using OpenTelemetry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you configure the Functions host to use OpenTelemetry, update your application code to output OpenTelemetry data. When you enable OpenTelemetry in both the host and your application code, you get better correlation between traces and logs that the Functions host process and your language worker process emit. 

How you instrument your application to use OpenTelemetry depends on your target OpenTelemetry endpoint:
Examples in this article assume your app uses `IHostApplicationBuilder`, which is available in version 2.x and later version of [Microsoft.Azure.Functions.Worker](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostapplicationbuilder). For more information, see [Version 2.x](<../../04_Languages_and_Development/dotnet_isolated_process_guide/04_Project_and_package_references.md#version-2x>) in the C# isolated worker model guide.

1. Run these commands to install the required assemblies in your app:

    ### [Application Insights](#tab/app-insights)

    > **Note**
    > Starting with version 3.0, the `Microsoft.ApplicationInsights.WorkerService` package leverages Azure Monitor Exporter. You can use this package to maintain the existing Application Insights configuration behaviors while internally using the Azure Monitor pipeline, including the OpenTelemetry exporter. You can use the `Microsoft.ApplicationInsights.WorkerService` package (v3.0 or later) instead of the `Azure.Monitor.OpenTelemetry.Exporter` package, which is shown in the following example.

    ```cmd
    dotnet add package Microsoft.Azure.Functions.Worker.OpenTelemetry
    dotnet add package OpenTelemetry.Extensions.Hosting 
    dotnet add package Azure.Monitor.OpenTelemetry.Exporter  
    ```

    ### [OTLP Exporter](#tab/otlp-export) 

    ```cmd
    dotnet add package Microsoft.Azure.Functions.Worker.OpenTelemetry
    dotnet add package OpenTelemetry.Extensions.Hosting 
    dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol   
    ```
    ---

1. In your Program.cs project file, add this `using` statement:

    ### [Application Insights](#tab/app-insights)

    ```csharp
    using Azure.Monitor.OpenTelemetry.Exporter; 
    ```

    ### [OTLP Exporter](#tab/otlp-export) 

    ```csharp
    using OpenTelemetry; 
    ```

    ---

1. Configure OpenTelemetry based on whether your project startup uses `IHostBuilder` or `IHostApplicationBuilder`. The latter was introduced in v2.x of the .NET isolated worker model extension.

    ### [IHostApplicationBuilder](#tab/ihostapplicationbuilder/app-insights)
    
    In *program.cs*, add this line of code after `ConfigureFunctionsWebApplication`:

    ```csharp
    builder.Services.AddOpenTelemetry()
        .UseFunctionsWorkerDefaults()
        .UseAzureMonitorExporter();
    ```

    ### [IHostBuilder](#tab/ihostbuilder/app-insights)
    
    In *program.cs*, add this `ConfigureServices` call in your `HostBuilder` pipeline:

    ```csharp
    .ConfigureServices(s =>
    {
        s.AddOpenTelemetry()
        .UseFunctionsWorkerDefaults()
        .UseAzureMonitorExporter();
    })
    ```

    ### [IHostApplicationBuilder](#tab/ihostapplicationbuilder/otlp-export)

    In *program.cs*, add this line of code after `ConfigureFunctionsWebApplication`:

    ```csharp
    builder.Services.AddOpenTelemetry()
        .UseFunctionsWorkerDefaults()
        .UseOtlpExporter();
    ```

    ### [IHostBuilder](#tab/ihostbuilder/otlp-export) 

    In *program.cs*, add this `ConfigureServices` call in your `HostBuilder` pipeline:

    ```csharp
    .ConfigureServices(s =>
    {
        s.AddOpenTelemetry()
        .UseFunctionsWorkerDefaults()
        .UseOtlpExporter();
    })
    ```

    ---

    You can export to both OpenTelemetry endpoints from the same app.
1. Add the required libraries to your app. The way you add libraries depends on whether you deploy using Maven or Kotlin and if you want to also send data to Application Insights.

    ### [Maven](#tab/maven/app-insights)

    ```xml
    <dependency>
      <groupId>com.microsoft.azure.functions</groupId>
      <artifactId>azure-functions-java-opentelemetry</artifactId>
      <version>1.0.0</version>
    </dependency>
    <dependency>
      <groupId>com.azure</groupId>
      <artifactId>azure-monitor-opentelemetry-autoconfigure</artifactId>
      <version>1.2.0</version>
    </dependency>
    ```

    ### [Kotlin](#tab/kotlin/app-insights)

    ```kotlin
    implementation("com.microsoft.azure.functions:azure-functions-java-opentelemetry:1.0.0")
    implementation("com.azure:azure-monitor-opentelemetry-autoconfigure:1.2.0")
    ```

    ### [Maven](#tab/maven/otlp-export) 

    ```xml
    <dependency>
      <groupId>com.microsoft.azure.functions</groupId>
      <artifactId>azure-functions-java-opentelemetry</artifactId>
      <version>1.0.0</version>
    </dependency>
    ```

    ### [Kotlin](#tab/kotlin/otlp-export) 

    ```kotlin
    implementation("com.microsoft.azure.functions:azure-functions-java-opentelemetry:1.0.0")
    ```

    ---

1. (Optional) Add this code to create custom spans:

    ```java
    import com.microsoft.azure.functions.opentelemetry.FunctionsOpenTelemetry;
    import io.opentelemetry.api.trace.Span;
    import io.opentelemetry.api.trace.SpanKind;
    import io.opentelemetry.context.Scope;
    
    Span span = FunctionsOpenTelemetry.startSpan(
            "com.contoso.PaymentFunction",  // tracer name
            "validateCharge",               // span name
            null,                           // parent = current context
            SpanKind.INTERNAL);
    
    try (Scope ignored = span.makeCurrent()) {
        // business logic here
    } finally {
        span.end();
    }
    ```

1. Install these npm packages in your project:
    
    ### [Application Insights](#tab/app-insights)
    
    ```bash
    npm install @opentelemetry/api 
    npm install @opentelemetry/auto-instrumentations-node 
    npm install @azure/monitor-opentelemetry-exporter 
    npm install @azure/functions-opentelemetry-instrumentation
    ```
    ### [OTLP Exporter](#tab/otlp-export) 

    ```bash
    npm install @opentelemetry/api 
    npm install @opentelemetry/auto-instrumentations-node 
    npm install @opentelemetry/exporter-logs-otlp-http 
    npm install @azure/functions-opentelemetry-instrumentation
    ```
    ---

2. Create a code file in your project, copy and paste the following code in this new file, and save the file as `src/index.js`:

    ### [Application Insights](#tab/app-insights)

    :::code language="javascript" source="~/azure-functions-nodejs-v4/js/src/otelAppInsights.js":::

    ### [OTLP Exporter](#tab/otlp-export) 

    :::code language="javascript" source="~/azure-functions-nodejs-v4/js/src/otelOtlp.js":::

    ---

3. Update the `main` field in your package.json file to include the new `src/index.js` file. For example: 

    ```json
    "main": "src/{index.js,functions/*.js}"
    ```
2. Create a code file in your project, copy and paste the following code in this new file, and save the file as `src/index.ts`:

    ### [Application Insights](#tab/app-insights)

    :::code language="typescript" source="~/azure-functions-nodejs-v4/ts/src/otelAppInsights.ts":::

    ### [OTLP Exporter](#tab/otlp-export) 

    :::code language="typescript" source="~/azure-functions-nodejs-v4/ts/src/otelOtlp.ts":::

    ---

3. Update the `main` field in your package.json file to include the output of this new `src/index.ts` file, which might look like this: 

    ```json
    "main": "dist/src/{index.js,functions/*.js}"
    ```
> **Important**
> OpenTelemetry output to Application Insights from the language worker isn't currently supported for PowerShell apps. You might instead want to use an OTLP exporter endpoint. When you configure your host for OpenTelemetry output to Application Insights, the logs generated by the PowerShell worker process are still forwarded, but distributed tracing isn't supported at this time.  

These instructions only apply for an OTLP exporter:

1. Add an application setting named `OTEL_FUNCTIONS_WORKER_ENABLED` with value of `True`.

1. Create an [app-level `Modules` folder](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#including-modules-in-app-content>) in the root of your app and run the following command:

    ```powershell
    Save-Module -Name AzureFunctions.PowerShell.OpenTelemetry.SDK
    ```
    
    This command installs the required `AzureFunctions.PowerShell.OpenTelemetry.SDK` module directly in your app. You can't use the `requirements.psd1` file to automatically install this dependency because [managed dependencies](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#dependency-management>) isn't currently supported in the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) preview.   

1. Add this code to your profile.ps1 file:

    ```powershell
    Import-Module AzureFunctions.PowerShell.OpenTelemetry.SDK -Force -ErrorAction Stop 
    Initialize-FunctionsOpenTelemetry 
    ```

1. Make sure these libraries are in your `requirements.txt` file, whether from uncommenting or adding yourself:

    ### [Application Insights](#tab/app-insights)

    ```text
    azure-monitor-opentelemetry
    ```
    ### [OTLP Exporter](#tab/otlp-export) 

    ```text
    opentelemetry-api
    opentelemetry-sdk
    opentelemetry-exporter-otlp
    opentelemetry-instrumentation-logging
    ```
    ---

1. Add this code to your `function_app.py` main entry point file:

    ### [Application Insights](#tab/app-insights)

    If you already added `PYTHON_APPLICATIONINSIGHTS_ENABLE_TELEMETRY=true` in your application settings, you can skip this step. To manually enable Application Insights collection without automatic instrumentation, add this code to your app:
   
    ```python
    from azure.monitor.opentelemetry import configure_azure_monitor 
    configure_azure_monitor() 
    ```
    ### [OTLP Exporter](#tab/otlp-export) 

    You must manually configure exporting traces, metrics, and logs by using OpenTelemetry. For more information, see [Instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/) for Python.

    This example shows a simple implementation for exporting logs:

    ```python
    logging.basicConfig(level=logging.DEBUG)

    from opentelemetry import _logs
    from opentelemetry.sdk._logs import LoggerProvider, LoggingHandler
    from opentelemetry.sdk._logs.export import BatchLogRecordProcessor
    from opentelemetry.exporter.otlp.proto.http._log_exporter import OTLPLogExporter

    # Initialize logging and an exporter that can send data to an OTLP endpoint by attaching OTLP handler to root logger
    # SELECT * FROM Log WHERE instrumentation.provider='opentelemetry'
    _logs.set_logger_provider(
        LoggerProvider(resource=Resource.create(OTEL_RESOURCE_ATTRIBUTES))
    )
    logging.getLogger().addHandler(
        LoggingHandler(
            logger_provider=_logs.get_logger_provider().add_log_record_processor(
                BatchLogRecordProcessor(OTLPLogExporter())
            )
        )
    )

    ```

    To learn how to use OpenTelemetry components to collect logs, review the [OpenTelemetry Logging SDK](https://opentelemetry-python.readthedocs.io/en/stable/sdk/_logs.html).

    ---

1. Review [Azure monitor Distro usage](https://github.com/Azure/azure-sdk-for-python/tree/main/sdk/monitor/azure-monitor-opentelemetry#usage) documentation for options on how to further configure the SDK.
  
For Go apps, the same worker setup is used for any OpenTelemetry destination. The middleware exports worker telemetry by using OTLP settings. Your OTLP endpoint can be a vendor endpoint or an OpenTelemetry Collector that forwards telemetry to another destination, such as Azure Monitor.

1. Make sure your project uses a version of the Go worker SDK that includes the OpenTelemetry middleware:

    ```console
    go get github.com/azure/azure-functions-golang-worker@latest
    go mod tidy
    ```

1. In your `main.go` file, import the OpenTelemetry middleware and register it before you register your functions:

    ```go
    package main

    import (
        "fmt"
        "log/slog"
        "net/http"

        "github.com/azure/azure-functions-golang-worker/middleware/otelfunc"
        "github.com/azure/azure-functions-golang-worker/sdk"
        "github.com/azure/azure-functions-golang-worker/worker"
    )

    func hello(w http.ResponseWriter, r *http.Request) {
        slog.InfoContext(r.Context(), "processing request", "path", r.URL.Path)
        fmt.Fprintln(w, "hello")
    }

    func main() {
        app := sdk.FunctionApp()
        app.Use(otelfunc.Middleware())

        app.HTTP("hello", hello,
            sdk.WithMethods("GET"),
            sdk.WithAuth("anonymous"),
        )
        worker.Start(app)
    }
    ```

The zero-argument middleware uses the standard `OTEL_EXPORTER_OTLP_*` application settings you configured earlier in this article. It creates invocation spans, correlates `slog` records emitted with the invocation context, and flushes telemetry after each invocation.

To create custom child spans, use the standard OpenTelemetry Go APIs with the invocation context. For HTTP triggers, use `r.Context()` as the parent context. For other trigger types, use the `context.Context` parameter passed to your handler.
