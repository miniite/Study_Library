---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/service_direct_privatelink"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for performance-intensive services

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure inbound (front-end) Private Link for performance-intensive services on the Databricks platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/service-direct-privatelink); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how to configure Private Link for inbound connectivity to performance-intensive services on the Azure Databricks platform. This private connection allows external clients and users to access services on the Azure Databricks platform, such as Zerobus Ingest and Lakebase Autoscaling.

### Benefits

- Enhanced security: Traffic between your network and Databricks services remains within the Azure network infrastructure.
- Access to performance-intensive services: Private connections to services like Zerobus Ingest and Lakebase Autoscaling.
- Compliance requirements: Meet regulatory requirements that mandate private network connectivity.
- Cost efficiency: Private Link costs less than public connectivity options such as NAT gateways.

Azure Databricks bills for certain networking costs associated with inbound Private Link connections to performance-intensive services. For more information, see [Understand Databricks networking costs](<../cost_management.md>).

## Sections (read in order)

1. [Requirements + Set up a private endpoint](<01_Requirements_Set_up_a_private_endp.md>)
2. [Limitations](<02_Limitations.md>)
