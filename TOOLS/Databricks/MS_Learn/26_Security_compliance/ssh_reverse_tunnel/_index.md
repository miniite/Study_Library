---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ssh_reverse_tunnel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to on-premises resources using an SSH reverse tunnel

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure an SSH reverse tunnel to connect Azure Databricks classic and serverless compute to on-premises resources without opening inbound firewall access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connect your on-premises resources to Azure Databricks without opening inbound firewall access. An on-premises tunnel host opens an outbound SSH connection to proxy virtual machines (VMs) in Azure, allowing Azure Databricks classic and serverless compute to reach your on-premises resources.

## Sections (read in order)

1. [How it works](<01_How_it_works.md>)
2. [Required and optional components](<02_Required_and_optional_components.md>)
3. [Tunnel proxy hub](<03_Tunnel_proxy_hub.md>)
4. [Configure Azure Databricks](<04_Configure_Azure_Databricks.md>)
5. [High availability and pipeline resilience](<05_High_availability_and_pipeline_res.md>)
