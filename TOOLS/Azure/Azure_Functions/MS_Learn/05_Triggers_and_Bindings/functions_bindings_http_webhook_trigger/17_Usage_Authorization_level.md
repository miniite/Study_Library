---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/17_Usage_Authorization_level"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger - Usage - Authorization level

[← Usage - Working with client identities](<16_Usage_Working_with_client_identiti.md>) · [Usage - Function access keys →](<18_Usage_Function_access_keys.md>) · section 17/21 of [Azure Functions HTTP trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/21)** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The authorization level is a string value that indicates the kind of [authorization key](#authorization-keys) that's required to access the function endpoint. For an HTTP triggered function, the authorization level can be one of the following values:

| Level value | Description |
| --- | --- |
|**anonymous**| No access key is required.|
|**function**| A function-specific key is required to access the endpoint. |
|**admin**| The master key is required to access the endpoint.|

When a level isn't explicitly set, authorization defaults to the `function` level.
When a level isn't explicitly set, the default authorization depends on the version of the Node.js model:

**Model v4**

Authorization defaults to the `anonymous` level.

**Model v3**

Authorization defaults to the `function` level.

---
