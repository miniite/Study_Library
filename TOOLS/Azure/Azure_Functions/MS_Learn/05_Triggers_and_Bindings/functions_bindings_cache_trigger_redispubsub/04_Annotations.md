---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_trigger_redispubsub/04_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redispubsub"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RedisPubSubTrigger for Azure Functions - Annotations

[← Attributes](<03_Attributes.md>) · [Configuration →](<05_Configuration.md>) · section 4/7 of [RedisPubSubTrigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to use RedisPubSubTrigger Azure Function with Azure Cache for Redis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redispubsub](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redispubsub); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Parameter                 | Description                                                                                                                                               | Required   | Default    |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|: -----:| -----:|
| `name`                    | Name of the variable holding the value returned by the function.                                                                                          |  Yes   |     |
| `connection` | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...`|  Yes   |     |
| `channel`                 | The pub sub channel that the trigger should listen to. Supports glob-style channel patterns.                                                               | Yes    |     |
