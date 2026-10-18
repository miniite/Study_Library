---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/custom_dns/02_Recommended_custom_DNS_configurati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom DNS best practices for Azure Databricks workspace virtual networks - Recommended custom DNS configuration

[← How Azure Databricks uses DNS in a VNet-injected workspace](<01_How_Azure_Databricks_uses_DNS_in_a.md>) · [Common custom DNS misconfigurations →](<03_Common_custom_DNS_misconfiguration.md>) · section 2/4 of [Custom DNS best practices for Azure Databricks workspace virtual networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Azure Databricks custom DNS best practices for VNet-injected workspaces cover conditional forwarding, Private Link name resolution, and troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your custom DNS servers don't have to resolve every Azure and public name themselves. The recommended pattern is to resolve the names you own and forward everything else to Azure.

### Forward unresolved queries to Azure DNS

Configure your custom DNS servers to conditionally forward the names they can't resolve to the Azure-provided DNS resolver at the virtual IP address `168.63.129.16`. Azure DNS resolves the Azure Databricks control plane, storage, metastore, and other Azure service names for you, and it keeps working as those addresses change.

Important

Don't fully replace Azure-provided DNS without conditional forwarding. If your custom DNS servers become authoritative for Azure or Azure Databricks domains and don't forward the queries they can't answer, resolution of required endpoints fails, and clusters can't start.

At a minimum, conditionally forward the following domains to Azure DNS, and forward any storage and Azure service domains your workloads use:

- `*.azuredatabricks.net`
- `*.privatelink.azuredatabricks.net`
- `*.databricksapps.com`

### Resolve Private Link endpoints

If your workspace uses [Azure Private Link](<../privatelink_concepts/_index.md>) for the classic compute plane connection, name resolution must return the private endpoint IP addresses rather than public addresses. Azure creates the private DNS zone `privatelink.azuredatabricks.net` and adds address records for your workspace endpoints, including the `databricks_ui_api` endpoint and the `browser_authentication` endpoint used for single sign-on. The browser authentication record uses the format `pl-auth.<region>`.

When a workspace uses custom DNS, its classic compute nodes send DNS queries to your custom DNS servers instead of to Azure DNS. A private DNS zone linked to a VNet is consulted only through the Azure-provided resolver at `168.63.129.16`, so linking the zone alone doesn't return the private endpoint addresses to compute that queries a custom resolver. Both of the following are required:

- Link the `privatelink.azuredatabricks.net` private DNS zone to the VNet where Azure DNS resolves the query: your workspace VNet, or the hub VNet that hosts your resolver in a hub-and-spoke topology. This gives Azure DNS the private endpoint address records to return.
- Configure your custom DNS servers to conditionally forward `*.privatelink.azuredatabricks.net` and `*.azuredatabricks.net` to Azure DNS at `168.63.129.16`. Forwarding is what sends the query into the linked private DNS zone. In a hub-and-spoke topology, forward to the central resolver that reaches Azure DNS.

If the private DNS zone isn't linked, or is linked but missing the address record for an endpoint, Azure DNS falls back to public recursion and returns the endpoint's public IP address. Name resolution appears to succeed, but traffic goes to the public endpoint instead of the private endpoint. Confirm that the linked zone holds the expected address records for every private endpoint the workspace uses.

Other Azure private endpoints, such as storage, use their own Azure private DNS zones, for example `privatelink.dfs.core.windows.net` and `privatelink.blob.core.windows.net`. Apply the same pattern: link those zones and conditionally forward the corresponding `privatelink` domains to Azure DNS so the linked zones are consulted. Private endpoint DNS integration has several scenarios depending on your setup. For details, see [Azure Private Endpoint DNS integration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration).

For the full front-end and back-end Private Link configuration, see [Configure classic compute plane private connectivity to Azure Databricks](<../private_link_standard/_index.md>) and [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).
