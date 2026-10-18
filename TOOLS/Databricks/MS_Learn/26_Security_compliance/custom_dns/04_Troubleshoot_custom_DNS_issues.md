---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/custom_dns/04_Troubleshoot_custom_DNS_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom DNS best practices for Azure Databricks workspace virtual networks - Troubleshoot custom DNS issues

[← Common custom DNS misconfigurations](<03_Common_custom_DNS_misconfiguration.md>) · [overview ↑](<_index.md>) · section 4/4 of [Custom DNS best practices for Azure Databricks workspace virtual networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Azure Databricks custom DNS best practices for VNet-injected workspaces cover conditional forwarding, Private Link name resolution, and troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/custom-dns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If clusters fail to start or lose connectivity, check DNS resolution from a cluster.

1. Create a cluster in the workspace. If the cluster fails to start and the event log shows an error such as `Cluster terminated. Reason: Control Plane Request Failure`, the cluster can't reach the control plane, which is often a name-resolution problem.
2. From a notebook on a running cluster, resolve a required endpoint to confirm that your custom DNS returns the expected address. For a Private Link workspace, verify that the workspace URL resolves to the private endpoint IP address rather than a public address.

   ```
   %sh
   nslookup adb-<workspace-id>.<n>.azuredatabricks.net
   nslookup tunnel.<region>.azuredatabricks.net
   ```

   If clusters can't start at all, for example because of a back-end Private Link problem, run these checks from an Azure VM in the workspace VNet's public subnet instead of from a notebook.
3. If resolution fails or returns the wrong address, verify the following. When a cluster fails to start because of DNS, the cluster event log names the network health check that failed, shown in parentheses:

   - The VNet's custom DNS server addresses are correct, and the compute subnets can reach those servers (`X_NHC_DNS_SERVER_UNREACHABLE`).
   - Your custom DNS servers conditionally forward the Azure and Azure Databricks domains to Azure DNS at `168.63.129.16` (`X_NHC_MULTIPLE_COMPONENTS_DNS_ERROR`, when the control plane or artifact storage names don't resolve).
   - For Private Link, the `privatelink.azuredatabricks.net` zone is linked to the VNet where Azure DNS resolves, your custom DNS servers forward the Azure Databricks domains to Azure DNS, and the expected address records exist (`X_NHC_CONTROL_PLANE_HTTP_ERROR`, when the control plane private endpoint doesn't resolve).
4. If clusters start but can't reach on-premises or other Azure platform as a service (PaaS) resources, confirm that [user-defined routes](<../udr.md>) exist for those destinations, because routing and DNS are configured separately.

If you still can't resolve the issue, contact your Microsoft and Azure Databricks account teams.

## Additional resources

- [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>)
- [Connect your Azure Databricks workspace to your on-premises network](<../on_prem_network/_index.md>)
- [User-defined route settings for Azure Databricks](<../udr.md>)
- [Configure classic compute plane private connectivity to Azure Databricks](<../private_link_standard/_index.md>)
- [Metastore, artifact Blob storage, system tables storage, log Blob storage, and Event Hubs endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc)
