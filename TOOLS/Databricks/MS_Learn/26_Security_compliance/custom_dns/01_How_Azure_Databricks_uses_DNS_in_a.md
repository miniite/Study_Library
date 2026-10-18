---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/custom_dns/01_How_Azure_Databricks_uses_DNS_in_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom DNS best practices for Azure Databricks workspace virtual networks - How Azure Databricks uses DNS in a VNet-injected workspace

[← overview](<_index.md>) · [Recommended custom DNS configuration →](<02_Recommended_custom_DNS_configurati.md>) · section 1/4 of [Custom DNS best practices for Azure Databricks workspace virtual networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Azure Databricks custom DNS best practices for VNet-injected workspaces cover conditional forwarding, Private Link name resolution, and troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Classic compute nodes run in your VNet's container (private) and host (public) subnets. During cluster startup and operation, those nodes must resolve and reach several Azure Databricks and Azure endpoints. If [secure cluster connectivity (SCC)](<../secure_cluster_connectivity/_index.md>) is enabled, each cluster opens an outbound connection to the SCC relay in the control plane during cluster creation, so name resolution must succeed before a cluster can come up.

The endpoints that classic compute depends on include:

| Endpoint | How it's reached |
| --- | --- |
| Azure Databricks control plane and web application | Regional IP ranges, represented by the `AzureDatabricks` service tag |
| Secure cluster connectivity (SCC) relay | The fully qualified domain name (FQDN) `tunnel.<region>.azuredatabricks.net` |
| Legacy Hive metastore | `consolidated-<region>-prod-metastore.mysql.database.azure.com` |
| Workspace root (DBFS) storage | The workspace storage account's `dfs` and `blob` endpoints |
| Artifact and log Blob storage | `dbartifactsprod<region>.blob.core.windows.net`, `dblogprod<region>.blob.core.windows.net` |
| Event Hubs (logging) | `prod-<region>-observabilityeventhubs.servicebus.windows.net` |
| External data sources and library repositories | Public DNS names, such as PyPI, Maven, and CRAN repositories |

Classic compute reaches the control plane and web application through regional IP ranges rather than a customer-facing hostname, so Azure Databricks recommends allowlisting them with the `AzureDatabricks` service tag in your route tables, network security groups, or firewall. Some firewalls, such as Palo Alto, can't consume Azure service tags. On those, allowlist the underlying IP ranges from the reference list instead.

The `AzureDatabricks` service tag already covers the SCC relay. If you allowlist specific IP addresses instead of the service tag, allowlist the SCC relay by its FQDN, because the IP addresses behind it change. Some regions fail over to a secondary region, so the reference list can show more than one `tunnel` FQDN for a region. Allowlist all of them. The metastore, storage, and Event Hubs endpoints belong to other Azure services with their own service tags, such as `Sql`, `Storage`, and `EventHub`. For the full, per-region list of addresses and FQDNs, see [Metastore, artifact Blob storage, system tables storage, log Blob storage, and Event Hubs endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc).
