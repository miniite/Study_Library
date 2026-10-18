---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_in_process_differences/01_Execution_model_comparison_table"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-in-process-differences"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Differences between the isolated worker model and the in-process model for .NET on Azure Functions - Execution model comparison table

[← overview](<_index.md>) · [Supported versions →](<02_Supported_versions.md>) · section 1/2 of [Differences between the isolated worker model and the in-process model for .NET on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Compares features and functionality differences between running .NET Functions in-process or as an isolated worker process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-in-process-differences](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-in-process-differences); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following table to compare feature and functional differences between the two models:

| Feature/behavior | Isolated worker model  |  In-process model<sup>3</sup> |
| ---- | ---- | ---- |
| [Supported .NET versions](#supported-versions) | Long Term Support (LTS) versions,<br/>Standard Term Support (STS) versions,<br/>.NET Framework | Long Term Support (LTS) versions, ending with .NET 8 |
| Core SDK and packages | [Azure.Functions.Sdk](https://www.nuget.org/packages/Azure.Functions.Sdk/)<sup>6</sup><br/>[Microsoft.Azure.Functions.Worker](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker/) | [Microsoft.NET.Sdk.Functions](https://www.nuget.org/packages/Microsoft.NET.Sdk.Functions/) |
| Binding extension packages | [Microsoft.Azure.Functions.Worker.Extensions.*](https://www.nuget.org/packages?q=Microsoft.Azure.Functions.Worker.Extensions) | [Microsoft.Azure.WebJobs.Extensions.*](https://www.nuget.org/packages?q=Microsoft.Azure.WebJobs.Extensions)  |
| Durable Functions | [Supported](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-dotnet-isolated-overview)| [Supported](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task) |
| Model types exposed by bindings | Simple types<br/>JSON serializable types<br/>Arrays/enumerations<br/>[Service SDK types](<../dotnet_isolated_process_guide/13_Bindings.md#sdk-types>)<sup>4</sup> | Simple types<br/>[JSON serializable](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonserializeroptions) types<br/>Arrays/enumerations<br/>Service SDK types<sup>4</sup> |
| HTTP trigger model types| [HttpRequestData] / [HttpResponseData]<br/>[HttpRequest] / [IActionResult] (using [ASP.NET Core integration][aspnetcore-integration])<sup>5</sup>| [HttpRequest] / [IActionResult]<sup>5</sup><br/>[HttpRequestMessage] / [HttpResponseMessage] |
| Output binding interactions | Return values in an expanded model with:<br/> - single or [multiple outputs](<../dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>)<br/> - arrays of outputs| Return values (single output only),<br/>`out` parameters,<br/>`IAsyncCollector` |
| Imperative bindings<sup>1</sup>  | Not supported - instead [work with SDK types directly](<../dotnet_isolated_process_guide/07_Start_up_and_configuration_Depende.md#register-azure-clients>) | [Supported](<../functions_dotnet_class_library/14_Binding_at_runtime.md#binding-at-runtime>) |
| Dependency injection | [Supported](<../dotnet_isolated_process_guide/_index.md>) (improved model consistent with .NET ecosystem) | [Supported](<../functions_dotnet_dependency_injection/_index.md>)  |
| Middleware | [Supported](<../dotnet_isolated_process_guide/_index.md>) | Not supported |
| Logging | [`ILogger<T>`]/[`ILogger`] obtained from [FunctionContext](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.functions.worker.functioncontext) or by using [dependency injection](<../dotnet_isolated_process_guide/_index.md>)| [`ILogger`] passed to the function<br/>[`ILogger<T>`] by using [dependency injection](<../functions_dotnet_dependency_injection/_index.md>) |
| Application Insights dependencies | [Supported](<../dotnet_isolated_process_guide/15_Logging.md#application-insights>) | [Supported](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/04_Collecting_telemetry_data.md#dependencies>) |
| Cancellation tokens | [Supported](<../dotnet_isolated_process_guide/11_Function_parameters.md#cancellation-tokens>) | [Supported](<../functions_dotnet_class_library/11_Cancellation_tokens.md#cancellation-tokens>) |
| Cold start times<sup>2</sup> | [Configurable optimizations](<../dotnet_isolated_process_guide/16_Performance_optimizations.md#performance-optimizations>) | Optimized |
| ReadyToRun | [Supported](<../dotnet_isolated_process_guide/16_Performance_optimizations.md#readytorun>) | [Supported](<../functions_dotnet_class_library/07_ReadyToRun.md#readytorun>) |
| [Flex Consumption] | [Supported](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/08_Billing.md#supported-language-stack-versions>) | Not supported |
| Aspire | [Supported](<../aspire_integration/_index.md>) | Not supported |

1. When you need to interact with a service using parameters determined at runtime, using the corresponding service SDKs directly is recommended over using imperative bindings. The SDKs are less verbose, cover more scenarios, and have advantages for error handling and debugging purposes. This recommendation applies to both models.
2. Cold start times could be additionally affected on Windows when using some preview versions of .NET due to just-in-time loading of preview frameworks. This impact applies to both the in-process and isolated worker models but can be noticeable when comparing across different versions. This delay for preview versions isn't present on Linux plans.
3. C# Script functions also run in-process and use the same libraries as in-process class library functions. For more information, see the [Azure Functions C# script (.csx) developer reference](<../functions_reference_csharp/_index.md>). 
4. Service SDK types include types from the [Azure SDK for .NET](https://learn.microsoft.com/en-us/dotnet/azure/sdk/azure-sdk-for-dotnet) such as [BlobClient](https://learn.microsoft.com/en-us/dotnet/api/azure.storage.blobs.blobclient).
5. ASP.NET Core types aren't supported for .NET Framework.
6. `Azure.Functions.Sdk` supports .NET 8 and later and .NET Framework. It doesn't support out-of-support target frameworks from .NET Core 2.x through .NET 7.

[HttpRequest]: /dotnet/api/microsoft.aspnetcore.http.httprequest
[IActionResult]: /dotnet/api/microsoft.aspnetcore.mvc.iactionresult
[HttpRequestData]: /dotnet/api/microsoft.azure.functions.worker.http.httprequestdata?view=azure-dotnet&preserve-view=true 
[HttpResponseData]: /dotnet/api/microsoft.azure.functions.worker.http.httpresponsedata?view=azure-dotnet&preserve-view=true
[HttpRequestMessage]: /dotnet/api/system.net.http.httprequestmessage
[HttpResponseMessage]: /dotnet/api/system.net.http.httpresponsemessage

[aspnetcore-integration]: ./dotnet-isolated-process-guide.md#aspnet-core-integration
