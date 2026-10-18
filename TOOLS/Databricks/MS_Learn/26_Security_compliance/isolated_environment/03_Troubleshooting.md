---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/isolated_environment/03_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Isolated environment - Troubleshooting

[← Implementation](<02_Implementation.md>) · [overview ↑](<_index.md>) · section 3/3 of [Isolated environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Complete network isolation with required firewall inspection and private workspace access for maximum security and strict compliance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a validation check fails or a workload can't connect to a required endpoint, use the cloud-specific table that follows to diagnose common issues.

| Issue | Cause | Resolution |
| --- | --- | --- |
| Cluster fails to start | Firewall blocking required endpoints or misconfigured private endpoints for SCC, Azure Databricks control plane, or storage accounts (NSG rules, routing) | Review firewall logs and add Azure Databricks infrastructure rules; verify private endpoint NSG rules allow traffic from cluster subnets; check UDRs |
| DNS resolution fails | Private DNS misconfigured | Verify private DNS zones and VNet links |
| Storage access fails | Private endpoint or routing issue | Check private endpoint configuration and route tables |
| Package installation fails | PyPI blocked by firewall | Add PyPI to firewall allow list |

## Ongoing maintenance

- **Firewall rules**: Review and update egress allow-lists regularly.
- **DNS management**: Update records when you add workspaces.
- **Endpoint monitoring**: Track private endpoint health and data transfer costs.
- **Network policies**: Add private endpoints for new approved data sources.
- **Remove firewall**: If firewall operational overhead is too high or compliance requirements relax, you can remove the firewall component and keep private connectivity and VPN access.
- **Downgrade to Hardened connectivity**: If private workspace access becomes a productivity barrier.

## Next steps

| Resource | Description |
| --- | --- |
| [Data exfiltration protection](<../data_exfiltration_protection.md>) | Detailed reference architecture for combining network and Unity Catalog controls to prevent data exfiltration. |
| [Networking](<../network.md>) | Networking options and concepts for Azure Databricks. |
