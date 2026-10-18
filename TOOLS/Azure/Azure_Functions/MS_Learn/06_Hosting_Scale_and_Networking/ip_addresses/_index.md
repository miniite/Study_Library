---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/ip_addresses"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# IP addresses in Azure Functions

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to find inbound and outbound IP addresses for function apps, and what causes them to change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses](https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains the following concepts related to IP addresses of function apps:

- Locating the IP addresses currently in use by a function app.
- Conditions that cause function app IP addresses to change.
- Restricting the IP addresses that can access a function app.
- Defining dedicated IP addresses for a function app.

IP addresses are associated with function apps, not with individual functions. Incoming HTTP requests can't use the inbound IP address to call individual functions; they must use the default domain name (functionappname.azurewebsites.net) or a custom domain name.

## Sections (read in order)

1. [Function app inbound IP address + Function app outbound IP addresses](<01_Function_app_inbound_IP_address_Fu.md>)
2. [Data center outbound IP addresses](<02_Data_center_outbound_IP_addresses.md>)
3. [Outbound IP address changes](<03_Outbound_IP_address_changes.md>)
4. [Dedicated IP addresses](<04_Dedicated_IP_addresses.md>)
