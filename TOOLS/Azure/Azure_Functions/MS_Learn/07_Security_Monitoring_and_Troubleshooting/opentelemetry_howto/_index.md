---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use OpenTelemetry with Azure Functions

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto)

<!-- explainer:start -->
> **From Microsoft Learn** - This article shows you how to enable export of application logs and traces from your function app using OpenTelemetry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to configure your function app to export log and trace data in an OpenTelemetry format. Azure Functions generates telemetry data on your function executions from both the Functions host process and the language-specific worker process in which your function code runs. By default, this telemetry data is sent to Application Insights by using the Application Insights SDK. However, you can choose to export this data by using OpenTelemetry semantics. While you can still use an OpenTelemetry format to send your data to Application Insights, you can now also export the same data to any other OpenTelemetry-compliant endpoint.  

You can obtain these benefits by enabling OpenTelemetry in your function app: 

+ Correlates data across traces and logs being generated both at the host and in your application code.
+ Enables consistent, standards-based generation of exportable telemetry data. 
+ Integrates with other providers that can consume OpenTelemetry-compliant data. 

Keep these considerations in mind when using this article: 

+ Try the [OpenTelemetry tutorial](<../../03_Tutorials/monitor_functions_opentelemetry_distributed_t/_index.md>), which is designed to help you get started quickly with OpenTelemetry and Azure Functions. This article uses the Azure Developer CLI (`azd`) to create and deploy a function app that uses OpenTelemetry integration for distributed tracing.

+ Because this article is targeted at your development language of choice, remember to choose the correct language at the top of the article.
+ OpenTelemetry currently isn't supported for [C# in-process apps](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).
+ OpenTelemetry is enabled at the function app level, both in host configuration (`host.json`) and in your code project. Functions also provides a client optimized experience for exporting OpenTelemetry data from your function code that's running in a language-specific worker process.

## Sections (read in order)

1. [Enable OpenTelemetry in the Functions host + Configure application settings](<01_Enable_OpenTelemetry_in_the_Functi.md>)
2. [Enable OpenTelemetry in your app](<02_Enable_OpenTelemetry_in_your_app.md>)
3. [Considerations for OpenTelemetry](<03_Considerations_for_OpenTelemetry.md>)
4. [Resource detectors and semantic conventions](<04_Resource_detectors_and_semantic_co.md>)
5. [Troubleshooting](<05_Troubleshooting.md>)
