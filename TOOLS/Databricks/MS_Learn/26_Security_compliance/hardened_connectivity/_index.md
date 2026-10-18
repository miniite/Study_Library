---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hardened_connectivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hardened connectivity

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity)

<!-- explainer:start -->
> **From Microsoft Learn** - Hardens ingress and egress on top of Managed security with context-based ingress policies, VPC endpoints, serverless egress controls, and an optional external firewall.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hardened connectivity builds on [Managed security](<../managed_security.md>) to add layered ingress and egress controls: context-based ingress (CBI), VPC endpoints, serverless egress controls, and an optional external firewall. Workspace access stays on the public internet, gated by CBI.

This architecture has:

- **Context-based workspace ingress**: Users sign in over the internet, and CBI policies restrict workspace access by network source, identity, authentication mechanism, and access scope. This is a simplicity trade-off compared to VPN-gated architectures.
- **Private cloud service access**: VPC endpoints (AWS) or service endpoints (Azure) keep cloud service traffic off the public internet.
- **Serverless egress control**: Network policies and NCC private endpoints govern outbound traffic from serverless compute.
- **Optional egress inspection**: Deploy an external firewall to inspect and log classic compute egress.
- **No VPN required**: Simplified user access without corporate network dependency.

Use this architecture when:

- Data security is the primary concern, not workspace access control.
- VPN complexity is a barrier to user productivity.
- IP-based access controls are sufficient for compliance.
- Your organization prefers cloud-first access patterns.

## Sections (read in order)

1. [Prerequisites + Architecture overview](<01_Prerequisites_Architecture_overvie.md>)
2. [Required components](<02_Required_components.md>)
3. [Implementation](<03_Implementation.md>)
