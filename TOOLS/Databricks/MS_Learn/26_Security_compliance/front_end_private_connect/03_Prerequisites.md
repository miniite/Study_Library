---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/03_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Prerequisites

[← Connectivity model](<02_Connectivity_model.md>) · [Configure private connectivity for an existing workspace →](<04_Configure_private_connectivity_for.md>) · section 3/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Review the following prerequisites and recommendations:

### Requirements

- The workspace is on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- Your workspace uses VNet injection. See [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>)
- You must have Azure permissions to create private endpoints and manage DNS records.

### Networking configuration

- A transit VNet configured for the following:
  - It acts as the primary transit point for all user/client traffic connecting to your Azure network.
  - It provides centralized connectivity for on-premises or other external networks.
  - It manages shared services and contains the primary route for outbound internet traffic (egress).
- Your private DNS zones are managed by Azure DNS.

## Best practices

Azure Databricks recommends the following for a resilient and manageable setup:

- Architecture: Your network must follow the Microsoft-recommended hub-spoke architecture. See [Hub-spoke network topology in Azure](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke).
- Isolated authentication workspace: For improved resilience, create a separate browser authentication workspace inside your transit VNet. This dedicated workspace should host the browser-authentication private endpoint, preventing a single point of failure if other workspaces are deleted. See [Create a `browser_authentication` workspace](#browser-auth-endpoint).
