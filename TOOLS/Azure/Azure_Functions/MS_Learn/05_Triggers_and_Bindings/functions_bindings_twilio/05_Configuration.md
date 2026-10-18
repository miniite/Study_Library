---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_twilio/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Twilio binding for Azure Functions - Configuration

[← Attributes](<04_Attributes.md>) · [overview ↑](<_index.md>) · section 5/5 of [Twilio binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Understand how to use Twilio bindings with Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file, which differs by runtime version:

| function.json property | Description|
|---------|------------------------|
|**type**| must be set to `twilioSms`.|
|**direction**| must be set to `out`.|
|**name**| Variable name used in function code for the Twilio SMS text message. |
|**accountSidSetting**| This value must be set to the name of an app setting that holds your Twilio Account Sid (`TwilioAccountSid`). When not set, the default app setting name is `AzureWebJobsTwilioAccountSid`. |
|**authTokenSetting**| This value must be set to the name of an app setting that holds your Twilio authentication token (`TwilioAccountAuthToken`). When not set, the default app setting name is `AzureWebJobsTwilioAuthToken`. |
|**from** |  This value is set to the phone number that the SMS text is sent from.|
|**body** |  This value can be used to hard code the SMS text message if you don't need to set it dynamically in the code for your function. |

In version 2.x, you set the `to` value in your code.

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

## Next steps

> [!div class="nextstepaction"]
> [Learn more about Azure functions triggers and bindings](<../functions_triggers_bindings/_index.md>)

[extension bundle]: ./extension-bundles.md
[Update your extensions]: ./functions-bindings-register.md
