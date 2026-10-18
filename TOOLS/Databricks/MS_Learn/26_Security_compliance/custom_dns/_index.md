---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/custom_dns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom DNS best practices for Azure Databricks workspace virtual networks

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks custom DNS best practices for VNet-injected workspaces cover conditional forwarding, Private Link name resolution, and troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you deploy a Azure Databricks workspace in your own virtual network ([VNet injection](<../vnet_inject/_index.md>)), you can configure the VNet to use custom DNS servers instead of the Azure-provided DNS. Custom DNS is common when a workspace must resolve on-premises hostnames, use a centralized DNS forwarder in a hub-and-spoke topology, or apply DNS-level filtering.

Custom DNS gives you control over name resolution, but it also makes name resolution your responsibility. If your custom DNS servers can't resolve the names that classic compute needs, clusters fail to start and lose outbound connectivity to external data sources and library repositories. This article describes the recommended custom DNS configuration for VNet-injected workspaces, the most common misconfigurations, and how to troubleshoot them.

Note

Custom DNS applies to the [classic compute plane](<../../18_Compute/compute.md>) in a VNet-injected workspace. Serverless compute runs in the Azure Databricks network and doesn't use your VNet's DNS configuration.

## Sections (read in order)

1. [How Azure Databricks uses DNS in a VNet-injected workspace](<01_How_Azure_Databricks_uses_DNS_in_a.md>)
2. [Recommended custom DNS configuration](<02_Recommended_custom_DNS_configurati.md>)
3. [Common custom DNS misconfigurations](<03_Common_custom_DNS_misconfiguration.md>)
4. [Troubleshoot custom DNS issues](<04_Troubleshoot_custom_DNS_issues.md>)
