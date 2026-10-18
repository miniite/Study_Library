---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/08_Network_security_controls_by_risk"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Network security controls by risk

[← Azure network architecture](<07_Azure_network_architecture.md>) · [Phase 4 outcomes →](<09_Phase_4_outcomes.md>) · section 8/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Customers with data and workloads that have varying risk levels can combine workspace and network controls to establish clear operational boundaries while reusing shared governance and platform services. A workspace boundary is an effective way to separate domains and environments (such as Dev vs. Prod) and to apply workspace-scoped controls. Network controls then provide an independent enforcement layer that constrains where workloads can run and which destinations they can reach, including access to internal services and the public internet.

**Tiered workspace model example**

Higher-risk workloads are placed in more restrictive connectivity environments. Workspaces aligned to restricted risk classifications are deployed into tighter VPC/VNet configurations and are limited to approved egress destinations, such as private repositories and internal services. Lower-risk workloads can operate in less restrictive network environments, preserving developer velocity and broader package access.

This model allows administrators to tune controls at multiple layers:

- **Workspace-level controls**: Define "who can do what" inside the workspace (access and execution guardrails).
- **Network-level controls**: Define "where workloads can connect" (VPC/VNet restrictions and egress controls).

The design goal is not to "pick the right layer," but to apply complementary controls. Use workspaces to create clean administrative boundaries and reduce blast radius between environments. Use network segmentation and egress controls to enforce connectivity constraints that remain effective even when users have broad capabilities inside a workspace.

For serverless workspaces, the same principle applies, but the control surface shifts from customer-managed network constructs to platform controls such as serverless egress control policies.

## Network architecture recommendations

**Recommended**

- Deploy workspaces into customer-managed virtual networks for maximum control.
- Subnets must be at least /26, but most use cases require at least /23 (see sizing details above).
- Align serverless NCC to customer-managed VNet/VPC settings.
- Use IP access lists to restrict access to known IP ranges.
- Use hub-and-spoke architecture for shared network resources across multiple workspaces.
- Plan for high availability by deploying resources across multiple availability zones.

**Evaluate based on requirements**

- For customers with strict network security policies:
  - Evaluate additional data exfiltration protections.
  - Consider using Private Link for highly sensitive workloads.
  - Configure network firewalls to control egress traffic.
