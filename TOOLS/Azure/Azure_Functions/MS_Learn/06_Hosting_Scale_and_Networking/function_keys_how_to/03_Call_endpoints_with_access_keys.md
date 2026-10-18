---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/function_keys_how_to/03_Call_endpoints_with_access_keys"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with access keys in Azure Functions - Call endpoints with access keys

[← Access key storage](<02_Access_key_storage.md>) · [Get your function access keys →](<04_Get_your_function_access_keys.md>) · section 3/5 of [Work with access keys in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about access keys in Azure Functions, including how to get and renew keys and how to use access keys when calling function endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a name="use-access-keys"></a>

You can call HTTP-triggered functions by using a URL that includes the function name. When you set the authorization level of a function to any value other than `anonymous`, you must also provide an access key in your request. You can include the access key in the URL by using the `?code=` query string or in the request header (`x-functions-key`). For more information, see [Access key authorization](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).

To access the runtime REST APIs (under `/admin/`), you must provide the master key (`_master`) in the `x-functions-key` request header. You can [disable administrative endpoints](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/_index.md>) by setting the `functionsRuntimeAdminIsolationEnabled` site property.
