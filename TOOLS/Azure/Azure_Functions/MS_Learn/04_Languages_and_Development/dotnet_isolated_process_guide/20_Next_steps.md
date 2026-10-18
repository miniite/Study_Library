---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/20_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Next steps

[← Preview .NET versions](<19_Preview_NET_versions.md>) · [overview ↑](<_index.md>) · section 20/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> [!div class="nextstepaction"]
> [Learn more about best practices for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/_index.md>)

> [!div class="nextstepaction"]
> [Migrate .NET apps to the isolated worker model][migrate]

> [!div class="nextstepaction"]
> [Integrate with Aspire](<../aspire_integration/_index.md>)

[migrate]: ./migrate-dotnet-to-isolated-model.md

[supported-versions]: #supported-versions

[Microsoft.Azure.Functions.Worker]: https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker/
[Microsoft.Azure.Functions.Worker.Sdk]: https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Sdk/

[HostBuilder]: /dotnet/api/microsoft.extensions.hosting.hostbuilder
[IHostApplicationBuilder]: /dotnet/api/microsoft.extensions.hosting.ihostapplicationbuilder
[IHost]: /dotnet/api/microsoft.extensions.hosting.ihost
[ConfigureFunctionsWorkerDefaults]: /dotnet/api/microsoft.extensions.hosting.workerhostbuilderextensions.configurefunctionsworkerdefaults?view=azure-dotnet&preserve-view=true#Microsoft_Extensions_Hosting_WorkerHostBuilderExtensions_ConfigureFunctionsWorkerDefaults_Microsoft_Extensions_Hosting_IHostBuilder_
[ConfigureAppConfiguration]: /dotnet/api/microsoft.extensions.hosting.hostbuilder.configureappconfiguration
[IServiceCollection]: /dotnet/api/microsoft.extensions.dependencyinjection.iservicecollection
[ConfigureServices]: /dotnet/api/microsoft.extensions.hosting.hostbuilder.configureservices
[FunctionContext]: /dotnet/api/microsoft.azure.functions.worker.functioncontext?view=azure-dotnet&preserve-view=true
[ILogger]: /dotnet/api/microsoft.extensions.logging.ilogger
[ILogger&lt;T&gt;]: /dotnet/api/microsoft.extensions.logging.ilogger-1
[ILoggerFactory]: /dotnet/api/microsoft.extensions.logging.iloggerfactory
[GetLogger]: /dotnet/api/microsoft.azure.functions.worker.functioncontextloggerextensions.getlogger
[GetLogger&lt;T&gt;]: /dotnet/api/microsoft.azure.functions.worker.functioncontextloggerextensions.getlogger#microsoft-azure-functions-worker-functioncontextloggerextensions-getlogger-1
[HttpRequestData]: /dotnet/api/microsoft.azure.functions.worker.http.httprequestdata?view=azure-dotnet&preserve-view=true
[HttpResponseData]: /dotnet/api/microsoft.azure.functions.worker.http.httpresponsedata?view=azure-dotnet&preserve-view=true
[HttpRequest]: /dotnet/api/microsoft.aspnetcore.http.httprequest
[HttpResponse]: /dotnet/api/microsoft.aspnetcore.http.httpresponse
[IActionResult]: /dotnet/api/microsoft.aspnetcore.mvc.iactionresult
[JsonSerializerOptions]: /dotnet/api/system.text.json.jsonserializeroptions

[vs-insiders]: https://visualstudio.microsoft.com/insiders/
