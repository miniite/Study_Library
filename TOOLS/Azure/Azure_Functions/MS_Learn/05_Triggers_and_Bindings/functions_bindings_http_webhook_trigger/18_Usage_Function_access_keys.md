---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/18_Usage_Function_access_keys"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger - Usage - Function access keys

[← Usage - Authorization level](<17_Usage_Authorization_level.md>) · [Usage - Access key authorization →](<19_Usage_Access_key_authorization.md>) · section 18/21 of [Azure Functions HTTP trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/21)** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions lets you use access keys to make it harder to access your function endpoints. Unless the authorization level on an HTTP triggered function is set to `anonymous`, requests must include an access key in the request. For more information, see [Work with access keys in Azure Functions](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).
