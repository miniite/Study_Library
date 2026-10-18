---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache/01_Scope_of_availability_for_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview of Azure functions for Azure Redis - Scope of availability for functions triggers and bindings + Install extension

[← overview](<_index.md>) · [Install bundle →](<02_Install_bundle.md>) · section 1/3 of [Overview of Azure functions for Azure Redis](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Azure Functions Azure Managed Redis
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Scope of availability for functions triggers and bindings

|Tier     | Azure Cache for Redis (Basic, Standard, Premium, Enterprise, Enterprise Flash) | Azure Managed Redis (Memory Optimized, Basic, Compute Optimized, Flash Optimized) | 
|---------|:---------:|:---------:|
|Pub/Sub  | Yes  | Yes  |
|Lists | Yes  | Yes   |
|Streams | Yes  | Yes  |
|Bindings | Yes  | Yes  |

> **Important**
> Redis triggers are currently only supported for functions running in either a [Elastic Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) or a dedicated [App Service plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>).

**Isolated worker model**

Functions run in an isolated C# worker process. To learn more, see [Guide for running C# Azure Functions in an isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

Add the extension to your project by installing [this NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Redis).

```bash
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Redis
```

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Functions run in the same process as the Functions host. To learn more, see [Develop C# class library functions using Azure Functions](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

Add the extension to your project by installing [this NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Redis).

```bash
dotnet add package Microsoft.Azure.WebJobs.Extensions.Redis
```

---
