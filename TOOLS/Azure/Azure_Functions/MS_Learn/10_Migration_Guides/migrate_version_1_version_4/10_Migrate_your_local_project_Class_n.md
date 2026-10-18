---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_1_version_4/10_Migrate_your_local_project_Class_n"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# <a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x - Migrate your local project - Class name changes

[← Migrate your local project - local.settings.json file](<09_Migrate_your_local_project_local_s.md>) · [Migrate your local project - Other code changes →](<11_Migrate_your_local_project_Other_c.md>) · section 10/12 of [<a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - This article shows you how to migrate your existing function apps running on version 1.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some key classes changed names between version 1.x and version 4.x. These changes are a result either of changes in .NET APIs or in differences between in-process and isolated worker process. The following table indicates key .NET classes used by Functions that could change when migrating:

**.NET 10**

| Version 1.x | .NET 10 |
| --- | --- | 
| `FunctionName` (attribute) | `Function` (attribute) | 
| `TraceWriter` | `ILogger<T>`, `ILogger`  |
| `HttpRequestMessage` | `HttpRequestData`, `HttpRequest` (with [ASP.NET Core integration]) |
| `HttpResponseMessage` | `HttpResponseData`, `IActionResult` (with [ASP.NET Core integration]) |

**.NET Framework 4.8**

| Version 1.x | .NET Framework 4.8 | 
| --- | --- | 
| `FunctionName` (attribute) | `Function` (attribute) |  
| `TraceWriter` | `ILogger<T>`, `ILogger` |
| `HttpRequestMessage` | `HttpRequestData` |
| `HttpResponseMessage` | `HttpResponseData` |

**.NET 8 (in-process model)**

| Version 1.x | .NET 8 (in-process) | 
| --- | --- | 
| `FunctionName` (attribute) | `FunctionName` (attribute) | 
| `TraceWriter` | `ILogger<T>`, `ILogger`  |
| `HttpRequestMessage` | `HttpRequest` |
| `HttpResponseMessage` | `IActionResult` |

---

[ASP.NET Core integration]: ./dotnet-isolated-process-guide.md#aspnet-core-integration

There might also be class name differences in bindings. For more information, see the reference articles for the specific bindings.
