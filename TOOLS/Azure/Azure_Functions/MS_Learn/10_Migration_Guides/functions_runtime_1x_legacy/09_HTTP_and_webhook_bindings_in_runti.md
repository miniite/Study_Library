---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/09_HTTP_and_webhook_bindings_in_runti"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - HTTP and webhook bindings in runtime 1.x

[← Service Bus bindings in runtime 1.x](<08_Service_Bus_bindings_in_runtime_1.md>) · [Twilio binding in runtime 1.x →](<10_Twilio_binding_in_runtime_1_x.md>) · section 9/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An HTTP-triggered function returns `HTTP 200 OK` with an empty body by default. Later runtime versions return `HTTP 204 No Content`.

For an HTTP trigger in *function.json*, use the `webHookType` property to configure the trigger to act as a webhook receiver for the specified provider. This property is specific to runtime 1.x.

Runtime 1.x doesn't support access to authenticated client information.

### Webhook mode

Webhook templates provide extra validation for webhook payloads. The `webHookType` binding property shows the webhook provider and controls the supported payload:

| Type value | Description |
| --- | --- |
| `genericJson` | A general-purpose webhook endpoint without logic for a specific provider. This setting restricts requests to HTTP POST with the `application/json` content type. |
| `github` | The function responds to [GitHub webhooks](https://developer.github.com/webhooks/). Don't use the `authLevel` property with GitHub webhooks. |
| `slack` | The function responds to [Slack webhooks](https://api.slack.com/outgoing-webhooks). Don't use the `authLevel` property with Slack webhooks. |

When you set `webHookType`, don't set the `methods` property.

To respond to GitHub webhooks, create the function with an HTTP trigger, set `webHookType` to `github`, and copy its URL and API key into the **Add webhook** page of the GitHub repository.

The Slack webhook generates a token, so configure a function-specific key with that token.

The webhook receiver component handles webhook authorization. The mechanism varies by webhook type, but each mechanism relies on a key. By default, the function key named `default` is used. To use another key, configure the webhook provider to send the key name in one of the following ways:

- In the `clientid` query string parameter, such as `https://<APP_NAME>.azurewebsites.net/api/<FUNCTION_NAME>?clientid=<KEY_NAME>`.
- In the `x-functions-clientid` request header.

For HTTP binding settings, see the [HTTP section of the runtime 1.x host.json reference](<../../11_Reference/functions_host_json_v1/04_http.md#http>).

## Warmup trigger in runtime 1.x

Runtime 1.x doesn't support the warmup trigger.

## SendGrid binding in runtime 1.x

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.SendGrid), version 2.x.

For SendGrid binding settings, see the [SendGrid section of the runtime 1.x host.json reference](<../../11_Reference/functions_host_json_v1/06_queues.md#sendgrid>).
