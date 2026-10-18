---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/10_Twilio_binding_in_runtime_1_x"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Twilio binding in runtime 1.x

[← HTTP and webhook bindings in runtime 1.x](<09_HTTP_and_webhook_bindings_in_runti.md>) · [overview ↑](<_index.md>) · section 10/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Twilio), version 1.x.

For runtime 1.x, use the following binding configuration properties in the *function.json* file:

| function.json property | Description |
| --- | --- |
| **type** | Set to `twilioSms`. |
| **direction** | Set to `out`. |
| **name** | Variable name used in function code for the Twilio SMS text message. |
| **accountSid** | Set to the name of an app setting that holds your Twilio Account Sid (`TwilioAccountSid`). When not set, the default app setting name is `AzureWebJobsTwilioAccountSid`. |
| **authToken** | Set to the name of an app setting that holds your Twilio authentication token (`TwilioAccountAuthToken`). When not set, the default app setting name is `AzureWebJobsTwilioAuthToken`. |
| **to** | Set to the phone number that the SMS text is sent to. |
| **from** | Set to the phone number that the SMS text is sent from. |
| **body** | Use to hard code the SMS text message if you don't need to set it dynamically in the code for your function. |

Use the preserved binding information in this article only to understand an existing app. Follow the runtime migration guide and the current binding documentation when you update the app.

## Frequently asked questions

### Is Azure Functions runtime 1.x still supported?

No. Support for Azure Functions runtime 1.x ended on September 14, 2026. Migrate affected apps to runtime 4.x for full support.

### Does a Python v1 or Node.js v4 programming model use runtime 1.x?

No. Language programming model versions are independent of the runtime version. The Python v1 and v2 programming models and the Node.js v3 and v4 programming models run on runtime 4.x.

## Related resources

- [Compare Azure Functions runtime versions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions)
- [Azure Functions runtime 1.x support announcement](https://aka.ms/azure-functions-retirements/hostv1)
- [Migrate apps from Azure Functions runtime 1.x to 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4)
