---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview of Azure functions for Azure Redis

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Functions Azure Managed Redis
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to use either Azure Managed Redis or Azure Cache for Redis with Azure Functions to create optimized serverless and event-driven architectures.

Azure Functions provides an event-driven programming model where triggers and bindings are key features. With Azure Functions, you can easily build event-driven serverless applications. Azure Redis services (Azure Managed Redis and Azure Cache for Redis) provide a set of building blocks and best practices for building distributed applications, including microservices, state management, pub/sub messaging, and more.

Azure Redis can be used as a trigger for Azure Functions, allowing you to initiate a serverless workflow. This functionality can be highly useful in data architectures like a write-behind cache, or any event-based architectures.

You can integrate Azure Redis and Azure Functions to build functions that react to events from Azure Redis or external systems.

| Action  | Direction |
|---------|-----------|
| [Trigger on Redis pub sub messages](<../functions_bindings_cache_trigger_redispubsub/_index.md>)   | Trigger |
| [Trigger on Redis lists](<../functions_bindings_cache_trigger_redislist/_index.md>)  | Trigger |
| [Trigger on Redis streams](<../functions_bindings_cache_trigger_redisstream/_index.md>) | Trigger |
| [Read a cached value](<../functions_bindings_cache_input/_index.md>) | Input |
| [Write a values to cache](<../functions_bindings_cache_output/_index.md>) | Output |

## Sections (read in order)

1. [Scope of availability for functions triggers and bindings + Install extension](<01_Scope_of_availability_for_function.md>)
2. [Install bundle](<02_Install_bundle.md>)
3. [Redis connection string](<03_Redis_connection_string.md>)
