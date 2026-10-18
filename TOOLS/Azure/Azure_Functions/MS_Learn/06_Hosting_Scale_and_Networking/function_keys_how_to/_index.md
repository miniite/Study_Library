---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/function_keys_how_to"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with access keys in Azure Functions

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about access keys in Azure Functions, including how to get and renew keys and how to use access keys when calling function endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions access keys act as shared secrets that authorize access to function endpoints. This article describes the kinds of access keys that Functions supports, and how to work with access keys.

While access keys provide some protection against unwanted access, consider other options to secure HTTP endpoints in production. For example, don't distribute shared secrets in a public app. If a public client calls your function, consider implementing these or other security mechanisms:

- [Enable App Service Authentication/Authorization](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/_index.md>)
- [Use Azure API Management (APIM) to authenticate requests](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/_index.md>)
- [Deploy your function app to a virtual network](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/20_Network_security.md#deploy-your-function-app-to-a-virtual-network>)
- [Deploy your function app in isolation](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/20_Network_security.md#deploy-your-function-app-in-isolation>)
 
Access keys provide the basis for HTTP authorization in HTTP-triggered functions. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).

## Sections (read in order)

1. [Access key types](<01_Access_key_types.md>)
2. [Access key storage](<02_Access_key_storage.md>)
3. [Call endpoints with access keys](<03_Call_endpoints_with_access_keys.md>)
4. [Get your function access keys](<04_Get_your_function_access_keys.md>)
5. [Renew or create access keys](<05_Renew_or_create_access_keys.md>)
