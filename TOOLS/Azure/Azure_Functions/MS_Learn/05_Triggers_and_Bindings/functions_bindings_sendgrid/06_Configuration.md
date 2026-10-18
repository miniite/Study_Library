---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_sendgrid/06_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions SendGrid bindings - Configuration

[← Annotations](<05_Annotations.md>) · [overview ↑](<_index.md>) · section 6/6 of [Azure Functions SendGrid bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Azure Functions SendGrid bindings reference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the binding configuration properties available in the  *function.json* file and the `SendGrid` attribute/annotation.

| *function.json* property |  Description | 
|--------------------------|---------------------|
| **type** | Must be set to `sendGrid`.| 
| **direction** | Must be set to `out`.| 
| **name** | The variable name used in function code for the request or request body. This value is `$return` when there's only one return value. | 
| **apiKey** |  The name of an app setting that contains your API key. If not set, the default app setting name is *AzureWebJobsSendGridApiKey*.|
| **to**| (Optional) The recipient's email address. | 
| **from**| (Optional) The sender's email address. |  
| **subject**|  (Optional) The subject of the email. | 
| **text**| (Optional) The email content. | 

Optional properties may have default values defined in the binding and either added or overridden programmatically.

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

<a name="host-json"></a>

## host.json settings

This section describes the configuration settings available for this binding in version 2.x and later. Settings in the host.json file apply to all functions in a function app instance. For more information about function app configuration settings, see [host.json reference for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-host-json).

```json
{
    "version": "2.0",
    "extensions": {
        "sendGrid": {
            "from": "Azure Functions <samples@functions.com>"
        }
    }
}
```  

|Property  |Default | Description |
|---------|---------|---------| 
|**from**|n/a|The sender's email address across all functions.|

## Next steps

> [!div class="nextstepaction"]
> [Learn more about Azure functions triggers and bindings](<../functions_triggers_bindings/_index.md>)

[extension bundle]: ./extension-bundles.md
[Update your extensions]: ./functions-bindings-register.md
