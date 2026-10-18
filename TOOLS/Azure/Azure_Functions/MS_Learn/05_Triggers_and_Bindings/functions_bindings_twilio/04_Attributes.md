---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_twilio/04_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Twilio binding for Azure Functions - Attributes

[← Example](<03_Example.md>) · [Configuration →](<05_Configuration.md>) · section 4/5 of [Twilio binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Understand how to use Twilio bindings with Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use attributes to define the output binding. C# script instead uses a [function.json configuration file](#configuration).  

**Isolated worker model**

The Twilio binding isn't currently supported for a function app running in an isolated worker process.

**In-process model**

In [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) function apps, use the [TwilioSmsAttribute](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions.Twilio/TwilioSMSAttribute.cs), which supports the following parameters.

| Attribute/annotation property | Description | 
|-------------------------------|-------------|
| **AccountSidSetting**| This value must be set to the name of an app setting that holds your Twilio Account Sid (`TwilioAccountSid`). When not set, the default app setting name is `AzureWebJobsTwilioAccountSid`. |
|**AuthTokenSetting**| This value must be set to the name of an app setting that holds your Twilio authentication token (`TwilioAccountAuthToken`). When not set, the default app setting name is `AzureWebJobsTwilioAuthToken`. |
| **To**| This value is set to the phone number that the SMS text is sent to.|
| **From**| This value is set to the phone number that the SMS text is sent from.|
| **Body**| This value can be used to hard code the SMS text message if you don't need to set it dynamically in the code for your function. |

---

## Annotations

The [TwilioSmsOutput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.twiliosmsoutput) annotation allows you to declaratively configure the Twilio output binding by providing the following configuration values:

 + 

Place the [TwilioSmsOutput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.twiliosmsoutput) annotation on an [`OutputBinding<T>`](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.outputbinding) parameter, where `T` may be any native Java type such as `int`, `String`, `byte[]`, or a POJO type.
