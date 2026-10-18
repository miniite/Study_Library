---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts/03_Secure_operation_Secure_HTTP_endpo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions - Secure operation - Secure HTTP endpoints

[← Secure operation - Log and monitor](<02_Secure_operation_Log_and_monitor.md>) · [Secure operation - Require HTTPS →](<04_Secure_operation_Require_HTTPS.md>) · section 3/20 of [Securing Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/20)** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

HTTP endpoints that you expose publicly provide a vector of attack for malicious actors. When securing your HTTP endpoints, use a layered security approach. Use these techniques to reduce the vulnerability of publicly exposed HTTP endpoints, ordered from most basic to most secure and restrictive:

+ [Require HTTPS](#require-https)
+ [Require access keys](#function-access-keys)
+ [Enable App Service Authentication/Authorization](#enable-app-service-authenticationauthorization)
+ [Use Azure API Management (APIM) to authenticate requests](#use-azure-api-management-apim-to-authenticate-requests)
+ [Deploy your function app to a virtual network](#deploy-your-function-app-to-a-virtual-network)
+ [Deploy your function app in isolation](#deploy-your-function-app-in-isolation)
