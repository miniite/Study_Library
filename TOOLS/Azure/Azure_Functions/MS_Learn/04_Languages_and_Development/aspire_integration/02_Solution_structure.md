---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/aspire_integration/02_Solution_structure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions with Aspire - Solution structure

[← Prerequisites](<01_Prerequisites.md>) · [Connection configuration with Aspire →](<03_Connection_configuration_with_Aspi.md>) · section 2/5 of [Azure Functions with Aspire](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use Azure Functions with Aspire, which simplifies authoring of distributed applications in the cloud.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration](https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A solution that uses Azure Functions and Aspire has multiple projects, including an [AppHost](https://aspire.dev/get-started/app-host/) and one or more Functions projects.

The AppHost is the entry point for your application. It orchestrates the setup of the components of your application, including the Functions project.

The solution typically also includes a *service defaults* project. This project provides a set of default services and configurations to be used across projects in your application.

### AppHost project

To successfully configure the integration, ensure that the AppHost project meets the following requirements:

- The AppHost references [Aspire.Hosting.Azure.Functions]. This package defines the integration.
- A C# AppHost references a Functions project and calls `AddAzureFunctionsProject<TProject>()`, or calls `AddAzureFunctionsProject(name, projectPath)` with the path to the project file. TypeScript AppHosts use the project-path form of `addAzureFunctionsProject`.
- Use `AddAzureFunctionsProject` instead of `AddProject`. A Functions project added by using `AddProject` can't start properly.

The following example shows a minimal `AppHost.cs` file for a C# AppHost project:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

builder.AddAzureFunctionsProject<Projects.MyFunctionsProject>("MyFunctionsProject");

builder.Build().Run();
```

### Azure Functions project

To successfully configure the integration, make sure that the Azure Functions project meets the following requirements:

- Target .NET 8 or later, use the .NET 9 SDK or later, and use the [isolated worker model](<../dotnet_isolated_process_guide/_index.md>).
- Reference [Microsoft.Azure.Functions.Worker], [Microsoft.Azure.Functions.Worker.Sdk], and, for HTTP triggers, [Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore].
- Your `Program.cs` file must use the `IHostApplicationBuilder` version of the [host instance startup](<../dotnet_isolated_process_guide/05_Start_up_and_configuration.md#start-up-and-configuration>). This requirement means that you must use `FunctionsApplication.CreateBuilder(args)`.
- If your solution includes a service defaults project, ensure that your Functions project is configured to use it:

  - The Functions project should include a project reference to the service defaults project.
  - Before you build `IHostApplicationBuilder` in `Program.cs`, include a call to `builder.AddServiceDefaults()`.

The following example shows a minimal `Program.cs` file for a Functions project used in Aspire:

```csharp
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);

builder.AddServiceDefaults();

builder.ConfigureFunctionsWebApplication();

builder.Build().Run();
```

This example doesn't include the default Application Insights configuration that appears in many other `Program.cs` examples and in the Azure Functions templates. Instead, you configure OpenTelemetry integration in Aspire by calling the `builder.AddServiceDefaults()` method.

To get the most out of the integration, consider the following guidelines:

- Don't include any direct Application Insights integrations in the Functions project. Monitoring in Aspire is instead handled through its OpenTelemetry support. You can configure Aspire to export data to Azure Monitor through the service defaults project.
- When Aspire runs the Functions project, prefer settings injected by the AppHost. You can keep equivalent settings in `local.settings.json` for running the project independently with `func start`; Aspire-injected environment variables override them.
