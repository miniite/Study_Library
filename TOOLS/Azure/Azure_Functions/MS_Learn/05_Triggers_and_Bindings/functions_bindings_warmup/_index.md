---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_warmup"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions warmup trigger

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to use the warmup trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to work with the warmup trigger in Azure Functions. A warmup trigger is invoked when an instance is added to scale a running function app. The warmup trigger lets you define a function that runs when a new instance of your function app is started. You can use a warmup trigger to preload custom dependencies so your functions are ready to start processing requests immediately. Some actions for a warmup trigger might include opening connections, loading dependencies, or running any other custom logic before your app begins receiving traffic.

The following considerations apply when using a warmup trigger:

* There can be only one warmup trigger function per function app, and it can't be invoked after the instance is already running.
* The name of the function that is the warmup trigger for your app should be `warmup` (case-insensitive). 
* The warmup trigger isn't available to apps running on the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>).
* Support for the warmup trigger is provided by default in all development environments. You don't have to manually install the package or register the extension.
* The warmup trigger is only called during scale-out operations, not during restarts or other nonscaling startups. Make sure your logic can load all required dependencies without relying on the warmup trigger. Lazy loading is a good pattern to achieve this goal.
* Dependencies created by warmup trigger should be shared with other functions in your app. To learn more, see [Static clients](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).
* If the [built-in authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization) (also known as Easy Auth) is used, [HTTPS Only](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-bindings#enforce-https) should be enabled for the warmup trigger to get invoked.

## Sections (read in order)

1. [Install extension + Example](<01_Install_extension_Example.md>)
2. [Usage](<02_Usage.md>)
