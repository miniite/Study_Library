---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_dotnet_dependency_injection"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-dependency-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dependency injection in .NET Azure Functions

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-dependency-injection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use dependency injection for registering and using services in .NET Azure Functions, including setup, configuration, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-dependency-injection](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-dependency-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions supports the dependency injection (DI) software design pattern, which is a technique to achieve [Inversion of Control (IoC)](https://learn.microsoft.com/en-us/dotnet/standard/modern-web-apps-azure-architecture/architectural-principles#dependency-inversion) between classes and their dependencies.

- Dependency injection in Azure Functions is built on the .NET Core Dependency Injection features. Familiarity with [.NET Core dependency injection](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) is recommended. There are differences in how you override dependencies and how configuration values are read with Azure Functions on the Consumption plan.

- Support for dependency injection begins with Azure Functions 2.x.

- Dependency injection patterns differ depending on whether your C# functions run [in-process](<../functions_dotnet_class_library/_index.md>) or [out-of-process](<../dotnet_isolated_process_guide/_index.md>).

> **Important**
> The guidance in this article applies only to [C# class library functions](<../functions_dotnet_class_library/_index.md>), which run in-process with the runtime. This custom dependency injection model doesn't apply to [.NET isolated functions](<../dotnet_isolated_process_guide/_index.md>), which lets you run .NET functions out-of-process. The .NET isolated worker process model relies on regular ASP.NET Core dependency injection patterns. To learn more, see [Dependency injection](<../dotnet_isolated_process_guide/_index.md>) in the .NET isolated worker process guide.

## Sections (read in order)

1. [Prerequisites + Register services](<01_Prerequisites_Register_services.md>)
2. [Use injected dependencies](<02_Use_injected_dependencies.md>)
3. [Service lifetimes](<03_Service_lifetimes.md>)
4. [Logging services](<04_Logging_services.md>)
5. [Working with options and settings](<05_Working_with_options_and_settings.md>)
6. [Using ASP.NET Core user secrets](<06_Using_ASP_NET_Core_user_secrets.md>)
7. [Customizing configuration sources](<07_Customizing_configuration_sources.md>)
