---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_sendgrid/04_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions SendGrid bindings - Attributes

[← Example](<03_Example.md>) · [Annotations →](<05_Annotations.md>) · section 4/6 of [Azure Functions SendGrid bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Azure Functions SendGrid bindings reference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use attributes to define the output binding. C# script instead uses a function.json configuration file.  

**Isolated worker model**

In [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) function apps, the `SendGridOutputAttribute` supports the following parameters:

| Attribute/annotation property | Description | 
|-------------------------------|-------------|
| **ApiKey** | The name of an app setting that contains your API key. If not set, the default app setting name is `AzureWebJobsSendGridApiKey`.|
| **To** | (Optional) The recipient's email address. | 
| **From** | (Optional) The sender's email address. |  
| **Subject** | (Optional) The subject of the email. | 
| **Text** | (Optional) The email content. | 

**In-process model**

In [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) function apps, use the [SendGridAttribute](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions.SendGrid/SendGridAttribute.cs), which supports the following parameters.

| Attribute/annotation property | Description | 
|-------------------------------|-------------|
| **ApiKey** | The name of an app setting that contains your API key. If not set, the default app setting name is `AzureWebJobsSendGridApiKey`.|
| **To** | (Optional) The recipient's email address. | 
| **From** | (Optional) The sender's email address. |  
| **Subject** | (Optional) The subject of the email. | 
| **Text** | (Optional) The email content. | 

---
