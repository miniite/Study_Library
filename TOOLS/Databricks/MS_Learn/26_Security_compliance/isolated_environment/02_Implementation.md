---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/isolated_environment/02_Implementation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Isolated environment - Implementation

[← Prerequisites + Required components](<01_Prerequisites_Required_components.md>) · [Troubleshooting →](<03_Troubleshooting.md>) · section 2/3 of [Isolated environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Complete network isolation with required firewall inspection and private workspace access for maximum security and strict compliance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Start from a deployed [Hardened connectivity](<../hardened_connectivity/_index.md>) baseline. The following phases add the private workspace access and required external firewall that define this architecture.

### Phase 1: Inbound controls

### Configure inbound Private Link

Configure inbound Private Link so user access to the Azure Azure Databricks UI and APIs is routed privately instead of over public IPs. See [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).

### Disable public network access

Set the workspace's **Public Network Access** to **Disabled** in the Azure portal. This is what actually blocks public ingress. Without it, the workspace still accepts internet traffic even with inbound Private Link configured.

### Test private user access

Test user access via VPN or Private Link to confirm that authenticated users can reach the workspace only through the private network path, and that public access is blocked.

### Phase 2: External firewall (required)

### Deploy an external firewall

Deploy Azure Firewall or a third-party network virtual appliance (NVA) in a hub VNet and connect the workspace VNet using VNet peering or a virtual hub.

### Route egress through the firewall with UDRs

Configure user-defined routes (UDRs) in the workspace subnets with a default route to the firewall so outbound traffic from Azure Databricks compute flows through the hub firewall. See [User-defined route settings for Azure Databricks](<../udr.md>).

### Configure firewall rules without TLS interception

Configure Azure Firewall application and network rules to allow only required Azure Databricks endpoints (see [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region)) without TLS interception on control plane and SCC relay traffic.

### Phase 3: Validation

### Verify egress control

Verify egress control by reviewing Azure Firewall logs and diagnostics to verify Azure Databricks traffic is inspected and limited according to policy.

### Confirm no public IP addresses

Confirm no public IP addresses are assigned to cluster nodes or other Azure Databricks-managed compute resources in the workspace VNet.

### Validate traffic flows through private paths

Validate that all control, data, and incoming traffic flows through the configured Private Link endpoints and hub firewall as designed.

The [Azure Databricks Terraform SRA](https://github.com/databricks/terraform-databricks-sra/tree/main/azure) provides Infrastructure-as-Code templates as a starting point for this deployment pattern.

## Validation

After you deploy the architecture, run the following checks to confirm that full network isolation, private connectivity, and egress controls work as configured.

| Check | Expected result |
| --- | --- |
| Workspace accessible via VPN | check marked yes |
| Workspace accessible without VPN | x mark no |
| Clusters launch with SCC | check marked yes (no public IPs) |
| Data access through private connections | check marked yes |
| Egress blocked without firewall approval | check marked yes |
| DNS resolves to private IPs | check marked yes |
