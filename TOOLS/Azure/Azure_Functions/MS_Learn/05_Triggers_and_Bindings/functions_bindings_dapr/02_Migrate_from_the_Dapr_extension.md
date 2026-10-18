---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr/02_Migrate_from_the_Dapr_extension"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Extension for Azure Functions - Migrate from the Dapr extension

[← Install extension + Install bundle](<01_Install_extension_Install_bundle.md>) · [Dapr enablement →](<03_Dapr_enablement.md>) · section 2/9 of [Dapr Extension for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn to use the Dapr triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can continue using Dapr in Azure Container Apps without the Azure Functions Dapr extension. This migration requires changes to your function code and Dapr callback configuration; installing a client SDK alone doesn't replace Dapr triggers.

1. Replace Dapr input and output bindings with calls to a [Dapr client SDK](https://docs.dapr.io/developing-applications/sdks/) or the [Dapr HTTP APIs](https://docs.dapr.io/reference/api/). Use the corresponding APIs for state reads and writes, secret retrieval, service invocation, message publishing, and output bindings. Preserve component names, app IDs, state keys, and metadata required by your existing app. Select APIs and SDK packages [supported in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/dapr-overview#supported-dapr-apis-components-and-tooling).

1. Replace extension-specific triggers with [HTTP-triggered functions](<../functions_bindings_http_webhook_trigger/_index.md>) and configure Dapr to call the new endpoints:

   | Existing trigger | Replacement |
   | --- | --- |
   | `daprServiceInvocationTrigger` | An HTTP endpoint that handles the invoked method. See [Dapr service invocation](https://docs.dapr.io/developing-applications/building-blocks/service-invocation/howto-invoke-discover-services/). |
   | `daprTopicTrigger` | An HTTP endpoint that receives topic messages, with a declarative or programmatic [Dapr subscription](https://docs.dapr.io/developing-applications/building-blocks/pubsub/subscription-methods/) that routes messages to it. |
   | `daprBindingTrigger` | An HTTP endpoint that accepts the binding's `POST` callbacks and `OPTIONS` discovery requests. See [Dapr input binding callbacks](https://docs.dapr.io/developing-applications/building-blocks/bindings/howto-triggers/). |

1. Update the [Dapr configuration in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/enable-dapr) to use the function app's HTTP listening port and the HTTP app protocol, rather than the extension's listener on port `3001`. Match callback routes to the function endpoints, accounting for the default `/api` route prefix. If you use programmatic pub/sub subscriptions, expose the discovery endpoint at the exact `/dapr/subscribe` path. Ensure Dapr can reach the required endpoints while preserving your app's authentication and access controls.

1. Verify state and secret access, service invocation, publishing, callback payloads, acknowledgments, retries, and duplicate-event handling before switching traffic. After all extension-specific bindings and triggers are replaced, remove the Dapr extension package or registration and the temporary bundle pin. Use the normal bundle configuration required by your remaining bindings.

The following sections describe configuration for existing apps that still use the Dapr extension before its retirement on April 20, 2027.
