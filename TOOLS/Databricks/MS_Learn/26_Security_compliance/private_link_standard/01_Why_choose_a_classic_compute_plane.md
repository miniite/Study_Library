---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/private_link_standard/01_Why_choose_a_classic_compute_plane"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute plane private connectivity to Azure Databricks - Why choose a classic compute plane Private Link connection only? + Architecture overview

[← overview](<_index.md>) · [Option 1: Configure for a new workspace →](<02_Option_1_Configure_for_a_new_works.md>) · section 1/4 of [Configure classic compute plane private connectivity to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Configure Azure Private Link for classic compute plane private connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Why choose a classic compute plane Private Link connection only?

Configuring a classic compute plane Private Link connection provides critical security and compliance benefits for your data processing environment:

- **Enhanced security**: Prevents Azure Databricks clusters from communicating with the control plane over the public internet.
- **Compliance requirements**: Helps meet strict regulatory and corporate compliance mandates that require all internal cloud traffic to remain on a private network.
- **Data exfiltration control**: Securing the compute plane connection reduces the risk of data exfiltration.
- **Eliminate public IP addresses**: Works with secure cluster connectivity to enable a fully private compute environment with no public IP addresses on your clusters.

In a classic compute plane Private Link setup, you deploy a private endpoint directly in your workspace VNet (virtual network). This endpoint gives Azure Databricks clusters a private path to control plane services like the secure cluster connectivity relay. All traffic flows over the Microsoft backbone network, and never touches the public internet.

![Azure Private Link network architecture.](<../../_media/pl_azure_be_decaad_cd07a9.png>)

### Requirements

- The workspace must be on the Premium plan.
- You have a Azure Databricks workspace deployed with VNet injection.
- You must have Azure permissions to create private endpoints and manage DNS records.

### Networking configuration

- A transit VNet configured for the following:
  - It acts as the primary transit point for all user/client traffic connecting to your Azure network.
  - It provides centralized connectivity for on-premises or other external networks.
  - It manages shared services and contains the primary route for outbound internet traffic (egress).
- A dedicated subnet must exist in your workspace VNet specifically for private endpoints. If one doesn't exist, create it.
- Your private DNS zones are managed by Azure DNS.

## Best practices

Azure Databricks recommends the following for a resilient and manageable setup:

- **Architecture**: Your network must follow the Microsoft-recommended hub-spoke architecture. See [Hub-spoke network topology in Azure](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke).
- **Isolated authentication workspace**: For improved resilience, create a separate browser authentication workspace inside your transit VNet. This dedicated workspace hosts the `browser_authentication` private endpoint and prevents a single point of failure if other workspaces are deleted.

## Configuration paths

Choose the path that matches your scenario:

### Option 1: Configure for a new workspace
