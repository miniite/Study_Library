---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/01_Private_connectivity_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Private connectivity overview

[← overview](<_index.md>) · [Choose the right Private Link implementation →](<02_Choose_the_right_Private_Link_impl.md>) · section 1/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Private Link enables secure, private connectivity from your Azure VNets and on-premises networks to Azure services, ensuring that your traffic remains isolated from the public internet. End-to-end private networking helps you meet security and compliance requirements and reduces the risk of data exfiltration.

You can enable inbound (front-end), outbound (serverless), or classic compute (back-end) Private Link connections independently or in combination. The right choice depends on your security and compliance requirements. For example, you can enforce private connectivity to your Azure Databricks resources while rejecting all public network connections automatically. This combined approach delivers comprehensive network isolation, reducing your attack surface and supporting compliance for sensitive workloads.

With Private Link, you can:

- Block data access from unauthorized networks or the public internet when using the Azure Databricks web application or APIs.
- Lower the risk of data exfiltration by restricting network exposure to approved private endpoints only.

## Video walkthrough

This video demonstrates how to configure Azure Private Link for Azure Databricks.
