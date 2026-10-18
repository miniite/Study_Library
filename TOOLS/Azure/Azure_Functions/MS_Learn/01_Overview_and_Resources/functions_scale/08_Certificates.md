---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scale/08_Certificates"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosting options - Certificates

[← Networking features](<07_Networking_features.md>) · [Billing →](<09_Billing.md>) · section 8/10 of [Azure Functions hosting options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Compare the various options you need to consider when choosing a hosting plan in which to run your function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need to manage certificates when you use a custom domain name with your function app, when your function code authenticates to an external service using a client certificate, or when you require mutual TLS (mTLS). The default `*.azurewebsites.net` domain already has a platform-managed certificate. The following table shows certificate support across hosting plans:

| Feature | [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/17_Configure_site_scoped_certificates.md#configure-site-scoped-certificates>) | [Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-certificate) | [Dedicated plan/ASE](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-certificate) | [Container Apps] | [Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-certificate) |
| --- | --- | --- | --- | --- | --- |
| Managed certificates | ✅ <sup>2</sup> | ✅ | ✅ | ✅ | ✅ |
| Private certificates (.pfx) | ✅ (3 per app) | ✅ (unlimited<sup>1</sup>) | ✅ (unlimited<sup>1</sup>) | [✅](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/custom-domains-certificates) | ✅ (unlimited<sup>1</sup>) |
| Public certificates (.cer) | ✅ (3 per app) | ✅ (unlimited<sup>1</sup>) | ✅ (unlimited<sup>1</sup>) | ✅ | ✅ (unlimited<sup>1</sup>) |
| Import from Key Vault<sup>2</sup> | ✅ | ✅ | ✅ | ✅ | ✅ |
| Certificate model | [Site-scoped](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/17_Configure_site_scoped_certificates.md#configure-site-scoped-certificates>) | [Webspace-scoped](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-tls) | [Webspace-scoped](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-tls) | [Per-environment](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/custom-domains-certificates) | [Webspace-scoped](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-tls) |
| Access from code | [Per-certificate toggle](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/17_Configure_site_scoped_certificates.md#make-a-certificate-accessible-to-your-code>) | [`WEBSITE_LOAD_CERTIFICATES`](<../../11_Reference/functions_app_settings/_index.md>) | [`WEBSITE_LOAD_CERTIFICATES`](<../../11_Reference/functions_app_settings/_index.md>) | [Environment variables](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/certificates-overview) | [`WEBSITE_LOAD_CERTIFICATES`](<../../11_Reference/functions_app_settings/_index.md>) |

1. Subject to [App Service plan limits](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/azure-subscription-service-limits#azure-app-service-limits).
2. Certificates imported from Key Vault are automatically synced within 24 hours after renewal.
