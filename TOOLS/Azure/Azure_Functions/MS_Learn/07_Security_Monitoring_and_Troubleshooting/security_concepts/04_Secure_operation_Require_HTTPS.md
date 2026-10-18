---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts/04_Secure_operation_Require_HTTPS"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions - Secure operation - Require HTTPS

[← Secure operation - Secure HTTP endpoints](<03_Secure_operation_Secure_HTTP_endpo.md>) · [Secure operation - Function access keys →](<05_Secure_operation_Function_access_k.md>) · section 4/20 of [Securing Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/20)** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, clients can connect to function endpoints by using either HTTP or HTTPS. Redirect HTTP to HTTPS because HTTPS uses the TLS protocol to provide a secure connection, which is both encrypted and authenticated. To learn how, see [Enforce HTTPS](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-bindings#enforce-https).

When you require HTTPS, also require the latest TLS version. To learn how, see [Enforce TLS versions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-bindings#enforce-tls-versions).

For more information, see [Secure connections (TLS)](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-security#https-and-certificates).

You only need to manage certificates when you use a custom domain name, need your function code to authenticate to an external service using a client certificate, or require mutual TLS (mTLS) from callers. The default `*.azurewebsites.net` domain already has a platform-managed certificate. Certificate behavior and limits depend on your hosting plan. For a comparison, see [Certificates](<../../01_Overview_and_Resources/functions_scale/08_Certificates.md#certificates>).
