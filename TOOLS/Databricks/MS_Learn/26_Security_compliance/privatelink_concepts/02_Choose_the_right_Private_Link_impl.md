---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/02_Choose_the_right_Private_Link_impl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Choose the right Private Link implementation

[← Private connectivity overview](<01_Private_connectivity_overview.md>) · [Inbound connectivity (front-end) →](<03_Inbound_connectivity_front_end.md>) · section 2/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this guide to determine which implementation best fits your needs.

| Consideration | Inbound (front-end) only | Outbound (serverless) only | Classic compute plane (back-end) only | Complete private isolation |
| --- | --- | --- | --- | --- |
| **Primary security goal** | Only authorized individuals can access my Azure Databricks resources. | Secure data access from serverless | Lock down classic compute plane | Maximum isolation (secure everything) |
| **User connectivity** | Private or public | Public (internet) | Public (internet) | Private only |
| **Serverless data access** | Public (internet) | Private (to customer resources) | Public (internet) | Private (to customer resources) |
| **Cluster connectivity to control plane** | Public (standard secure path) | Public (standard secure path) | Private (required) | Private (required) |
| **Prerequisites** | Premium plan, VNet injection, SCC | Premium plan | Premium plan, VNet injection, SCC | Premium plan, VNet injection, SCC |
| **Workspace network access setting** | Public access enabled | No change required | Public access enabled | Public access disabled |
| **Required NSG rules** | AllRules | N/A | NoAzureDatabricksRules | NoAzureDatabricksRules |
| **Required private endpoints** | Front-end (databricks\_ui\_api), browser auth, custom URL and account-level access (general\_access) | NCC private endpoints | Back-end (databricks\_ui\_api) | All (front-end, back-end, browser auth, NCC) |
| **Relative cost** | Cost per endpoint and data transfer | Cost per endpoint and data processed | Cost per endpoint and data transfer | Can be a higher cost (all endpoints, including data transfer and processing) |
