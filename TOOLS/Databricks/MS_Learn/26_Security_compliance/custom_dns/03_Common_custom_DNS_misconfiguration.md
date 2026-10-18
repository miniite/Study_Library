---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/custom_dns/03_Common_custom_DNS_misconfiguration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom DNS best practices for Azure Databricks workspace virtual networks - Common custom DNS misconfigurations

[← Recommended custom DNS configuration](<02_Recommended_custom_DNS_configurati.md>) · [Troubleshoot custom DNS issues →](<04_Troubleshoot_custom_DNS_issues.md>) · section 3/4 of [Custom DNS best practices for Azure Databricks workspace virtual networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Azure Databricks custom DNS best practices for VNet-injected workspaces cover conditional forwarding, Private Link name resolution, and troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Most custom DNS support cases come from one of the following misconfigurations:

- **No forwarding to Azure DNS.** Custom DNS servers can't resolve Azure Databricks control plane, storage, or metastore names and don't forward the queries to `168.63.129.16`. Clusters fail to start, or fail to reach storage and the metastore after starting.
- **Missing Private DNS zone link, forwarding, or records.** The workspace uses Private Link, but the VNet isn't linked to the `privatelink.azuredatabricks.net` zone, doesn't forward to Azure DNS, or the linked zone is missing the correct address record for an endpoint. Names resolve to public IP addresses, the wrong address, or nothing, so private connectivity fails.
- **Custom DNS servers unreachable.** The custom DNS server addresses on the VNet are wrong, or network rules block the compute subnets from reaching them, for example when the workspace VNet isn't peered with the VNet that hosts your custom DNS servers. All name resolution fails.
- **On-premises resolver without Azure forwarding.** DNS queries route to an on-premises resolver that resolves internal names but can't resolve or forward Azure names. Add conditional forwarding for the Azure and Azure Databricks domains.
- **Blocked library repositories.** DNS resolves the required Azure Databricks endpoints but not the public library repositories, so library installations from PyPI, Maven, or CRAN fail.
