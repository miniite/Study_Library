---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/service_direct_privatelink/02_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for performance-intensive services - Limitations

[← Requirements + Set up a private endpoint](<01_Requirements_Set_up_a_private_endp.md>) · [overview ↑](<_index.md>) · section 2/2 of [Configure inbound Private Link for performance-intensive services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Configure inbound (front-end) Private Link for performance-intensive services on the Databricks platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Each account is limited to 20 private endpoints for performance-intensive services per region and 100 per account. Contact your Azure Databricks account team for quota increases.

## Additional resources

| Resource | Description |
| --- | --- |
| [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>) | Learn how to deploy Azure Databricks in your Azure Virtual Network, also known as VNet injection. |
| [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>) | Learn how to configure Private Link for inbound connections. |
| [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) | Learn about the IP and domains available for each region. |
