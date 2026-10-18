---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_3_version_4/09_Migrate_your_local_project_Class_n"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate apps from Azure Functions version 3.x to version 4.x - Migrate your local project - Class name changes

[← Migrate your local project - host.json file](<08_Migrate_your_local_project_host_js.md>) · [Migrate your local project - Other code changes →](<10_Migrate_your_local_project_Other_c.md>) · section 9/14 of [Migrate apps from Azure Functions version 3.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/14)** - Learn how to migrate your existing function apps running on version 3.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some key classes changed names between versions. These changes are a result either of changes in .NET APIs or in differences between in-process and isolated worker process. The following table indicates key .NET classes used by Functions that could change when migrating:

**.NET 10**

| .NET Core 3.1 | .NET 5 | .NET 10 |
| --- | --- | --- | 
| `FunctionName` (attribute) | `Function` (attribute) | `Function` (attribute) | 
| `ILogger` | `ILogger` | `ILogger`, `ILogger<T>` |
| `HttpRequest` | `HttpRequestData` | `HttpRequestData`, `HttpRequest` (with [ASP.NET Core integration]) |
| `IActionResult` | `HttpResponseData` | `HttpResponseData`, `IActionResult` (with [ASP.NET Core integration]) |
| `FunctionsStartup` (attribute) | Uses [`Program.cs`](#programcs-file) instead | Uses [`Program.cs`](#programcs-file) instead | 

**.NET Framework 4.8**

| .NET Core 3.1  | .NET 5 |.NET Framework 4.8 | 
| --- | --- | --- | 
| `FunctionName` (attribute) | `Function` (attribute) | `Function` (attribute) | 
| `ILogger` | `ILogger` | `ILogger`, `ILogger<T>` |
| `HttpRequest` | `HttpRequestData` | `HttpRequestData`|
| `IActionResult` | `HttpResponseData` | `HttpResponseData`|
| `FunctionsStartup` (attribute) | Uses [`Program.cs`](#programcs-file) instead | Uses [`Program.cs`](#programcs-file) instead | 

**.NET 8 (in-process model)**

| .NET Core 3.1  | .NET 5 |  .NET 8 (in-process) | 
| --- | --- | --- | 
| `FunctionName` (attribute) | `Function` (attribute) | `FunctionName` (attribute) | 
| `ILogger` | `ILogger` | `ILogger` |
| `HttpRequest` | `HttpRequestData` | `HttpRequest` |
| `IActionResult` | `HttpResponseData` | `IActionResult` |
| `FunctionsStartup` (attribute) | Uses [`Program.cs`](#programcs-file) instead | `FunctionsStartup` (attribute) |

---

[ASP.NET Core integration]: ./dotnet-isolated-process-guide.md#aspnet-core-integration

There might also be class name differences in bindings. For more information, see the reference articles for the specific bindings.
