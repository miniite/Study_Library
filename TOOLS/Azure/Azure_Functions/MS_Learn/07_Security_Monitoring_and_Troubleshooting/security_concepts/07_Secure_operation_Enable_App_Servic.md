---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts/07_Secure_operation_Enable_App_Servic"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions - Secure operation - Enable App Service Authentication/Authorization

[← Secure operation - Disable administrative endpoints](<06_Secure_operation_Disable_administr.md>) · [Secure operation - Use Azure API Management (APIM) to authenticate requests →](<08_Secure_operation_Use_Azure_API_Man.md>) · section 7/20 of [Securing Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/20)** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The App Service platform lets you use Microsoft Entra ID and several non-Microsoft identity providers to authenticate clients. Use this strategy to implement custom authorization rules for your functions. You can work with user information from your function code. For more information, see [Authentication and authorization in Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization) and [Working with client identities](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).
