---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/on_prem_network"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Azure Databricks workspace to your on-premises network

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to your on-premises network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to establish connectivity from your Azure Databricks workspace to your on-premises network. Traffic is routed via a transit virtual network (VNet) to the on-premises network, using the following hub-and-spoke topology.

![Virtual network deployment](<../../_media/azure_networking_transit_vnet_d5db3d_12ff43.png>)

If you need assistance following this guide, contact your Microsoft and Databricks account teams.

## Sections (read in order)

1. [Requirements + Set up on-premises connectivity](<01_Requirements_Set_up_on_premises_co.md>)
2. [Optional configuration steps](<02_Optional_configuration_steps.md>)
