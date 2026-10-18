---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/05_Design_data_exfiltration_protectio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Design data exfiltration protection

[← Design IP access control strategy](<04_Design_IP_access_control_strategy.md>) · [Design serverless connectivity (NCC) →](<06_Design_serverless_connectivity_NCC.md>) · section 5/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data exfiltration protection for workspaces can be set up by securing the network, restricting routing, and adding a network firewall to restrict outbound access from workspaces.

**Data exfiltration protection patterns**

- **Network segmentation**: Deploy workspaces in isolated VNETs.
- **Egress filtering**: Use network firewalls to control outbound traffic.
- **Private connectivity**: Use Private Link to prevent internet exposure.
- **Workspace features**: Disable features that could leak data (for example, notebook export, data download buttons).

**Best practices for data exfiltration protection**

- Evaluate data exfiltration protections based on data sensitivity.
- Use Private Link for highly sensitive environments.
- Configure network firewalls to allow only required destinations.
- Disable workspace features that could enable data exfiltration.

For detailed data exfiltration setup guidance, see [Networking](<../../26_Security_compliance/network.md>).

## Design Private Link strategy

Private Link enables private connectivity from cloud providers' virtual networks and on-premises networks to the cloud providers' services, thereby avoiding exposure to the public internet.

**Private Link architecture**

- **Front-end Private Link**: Private connectivity to workspace UI and APIs.
- **Back-end Private Link**: Private connectivity from compute to control plane services.

Private Link is only supported at the workspace level. IP access lists can continue to protect account-level services.

**Best practices for Private Link**

- Use Private Link for workspaces with highly sensitive data.
- Enable both front-end and back-end Private Link for maximum isolation.
- Plan DNS configuration for Private Link endpoints.
- Test Private Link connectivity before production use.
