---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_firewall_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a firewall for serverless compute access

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure firewalls so Azure Databricks serverless compute can reach your S3, Azure storage, Google Cloud, and other firewalled resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks serverless compute connects to your cloud resources through managed network infrastructure. If firewalls protect your cloud resources, you must allow traffic from serverless compute. The configuration method depends on the type of resource:

- **Azure storage accounts in your workspace's region**: Associate your storage account with a [network security perimeter (NSP)](#configure-an-azure-network-security-perimeter-for-azure-storage-accounts) and allow the `AzureDatabricksServerless` service tag.

- **Other resources**: Allowlist the [outbound IP addresses](#outbound-ip-addresses-for-other-resources) published by Azure Databricks.

Note

If you require dedicated, private connectivity to your resources, use an outbound Private Link connection to reach your resource instead of allowlisting IP addresses. See [Configure private connectivity to resources in your VNet](<../pl_to_internal_network.md>).

## Sections (read in order)

1. [Configure an Azure network security perimeter for Azure storage accounts](<01_Configure_an_Azure_network_securit.md>)
2. [Configure access to other resources using outbound IP addresses](<02_Configure_access_to_other_resource.md>)
