---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/isolated_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Isolated environment

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment)

<!-- explainer:start -->
> **From Microsoft Learn** - Complete network isolation with required firewall inspection and private workspace access for maximum security and strict compliance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Isolated environment architecture inherits the [Hardened connectivity](<../hardened_connectivity/_index.md>) baseline and adds two requirements: private workspace access and a required external firewall. Workspace access is gated by VPN or inbound Private Link, never the public internet. All classic compute egress flows through the firewall for inspection and policy enforcement.

This architecture has:

- **Complete network isolation**: All traffic flows through private connections.
- **Private workspace access**: VPN or inbound Private Link only. The workspace is unreachable from the public internet.
- **Required egress inspection**: Firewall inspection of all classic compute outbound traffic.
- **Data exfiltration prevention**: Network-layer controls block unauthorized data transfer.

Use this architecture when:

- Workspace access must be private, like over VPN or inbound Private Link.
- Handling data in highly regulated industries, for example financial services, healthcare, government.
- Compliance frameworks require egress controls (for example, SOC 2, HIPAA, PCI DSS, and FedRAMP).
- Implementing enterprise zero-trust security frameworks.
- Data exfiltration prevention is a requirement.

## Sections (read in order)

1. [Prerequisites + Required components](<01_Prerequisites_Required_components.md>)
2. [Implementation](<02_Implementation.md>)
3. [Troubleshooting](<03_Troubleshooting.md>)
