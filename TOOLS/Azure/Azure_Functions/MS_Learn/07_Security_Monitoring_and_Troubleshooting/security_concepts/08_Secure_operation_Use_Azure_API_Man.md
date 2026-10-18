---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts/08_Secure_operation_Use_Azure_API_Man"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions - Secure operation - Use Azure API Management (APIM) to authenticate requests

[← Secure operation - Enable App Service Authentication/Authorization](<07_Secure_operation_Enable_App_Servic.md>) · [Secure operation - Permissions →](<09_Secure_operation_Permissions.md>) · section 8/20 of [Securing Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/20)** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

APIM provides various API security options for incoming requests. For more information, see [API Management authentication policies](https://learn.microsoft.com/en-us/azure/azure-functions/../api-management/api-management-policies#authentication-and-authorization). By using APIM, you can configure your function app to accept requests only from the IP address of your APIM instance. For more information, see [IP address restrictions](<../../06_Hosting_Scale_and_Networking/ip_addresses/03_Outbound_IP_address_changes.md#ip-address-restrictions>).
