---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/01_Choose_a_governance_operational_mo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Choose a governance operational model

[← overview](<_index.md>) · [Design metastore architecture →](<02_Design_metastore_architecture.md>) · section 1/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before designing your Unity Catalog architecture, select a governance operational model that aligns with your organizational structure and data culture. The governance model determines how data ownership, access control, and policy enforcement are managed across your organization.

**Governance model options**

- **Centralized governance**: Each business unit or domain operates in a different business boundary, but all units fall under the same operational boundary that governs all data and AI assets (multi-tenancy). A single platform or data governance team controls all data assets, policies, and access.

  ![Centralized governance model.](<../../_media/centralized_05c154_817ae1.png>)
- **Decentralized governance**: Each business unit or domain has an independent business and operational boundary (meaning it has its own tenant). Governance is delegated to each business unit to define and enforce its own policies independently with minimal central oversight.

  ![Decentralized governance model.](<../../_media/decentralized_f58f80_dfb2c5.png>)
- **Federated governance**: Each business unit or domain has an independent business and operational boundary. However, governance policies are defined by a centralized governance office and enforced by each business unit. Critical assets are governed by the governance office (for example, shared data products).

  ![Federated governance model.](<../../_media/federated_6626e5_c03f6b.png>)
- **Hybrid governance**: A model between centralized and decentralized, allowing each business unit or domain to govern its own data (decentralized). However, critical business data is collected and governed in one place for all to use (centralized).

  ![Hybrid governance model.](<../../_media/hybrid_8b6bc6_b8f879.png>)

**Best practices for governance models**

- Start with federated governance for most organizations (balances control and agility).
- Use centralized governance for highly regulated industries (for example, finance, healthcare, government).
- Document roles and responsibilities clearly for each governance model.
- Align governance model with existing organizational structures.
- Review and adjust governance model as your data platform matures.

|  | **Centralized governance** | **Decentralized governance** | **Federated governance** | **Hybrid governance** |
| --- | --- | --- | --- | --- |
| **Definition** | A single central authority controls all data and AI policies across the organization. | Each business unit independently manages its own data and AI policies. | Central teams set guidelines and standards, while local teams have autonomy to implement them. | Core data and policies are centrally managed, while business units control their domain-specific data and policies. |
| **Decision-making** | All decisions flow through a central team using a top-down approach. | Business units make decisions independently without central coordination. | Central teams establish guidelines, and local teams make decisions within those boundaries. | Central teams make decisions for core data and infrastructure. Business units make their own decisions for domain-specific needs. |
| **Data ownership** | A central team owns and manages all data assets. | Individual teams or business units own their data with no shared governance. | Multiple teams share ownership responsibilities across the organization. | Central teams own core shared data. Business units own their domain-specific data. |
| **Scalability** | Scaling depends on the central team's capacity and can become a bottleneck as the organization grows. | Business units can scale independently, but coordination between teams may be difficult. | Organizations can scale while maintaining coordination through established governance structures. | Core data scales with central resources. Business units scale independently for their domains. |
| **Compliance and security** | Policies are consistently enforced across the organization with strong central oversight. | Enforcement varies by team, which can lead to security gaps and inconsistent practices. | Central teams set security standards and local teams enforce them within their domains. | Core data follows strict compliance rules. Business units have flexibility for domain-specific requirements. |
| **Operational efficiency** | Operations are efficient but can be slowed by bureaucratic processes and approval chains. | Teams work quickly and adapt easily, but efforts may be duplicated and silos can form. | Organizations balance efficiency and flexibility, though extensive coordination can slow decision-making. | Core operations may have bottlenecks. Business units operate efficiently within their domains. |
| **Use case suitability** | Best for highly regulated industries like finance and healthcare that require strict oversight. | Best for agile businesses, startups, and innovation-driven organizations that prioritize speed. | Best for large enterprises and multinational corporations that need both central standards and local flexibility. | Best for organizations with mixed needs, such as fintech companies that balance compliance requirements with innovation. |

Your choice of governance operational model impacts your metastore design. In a centralized model, you can assign a single metastore admin. In a decentralized model, manage permissions through automated deployment pipelines (using CI/CD tools such as Terraform) rather than delegating to individual business unit or environment administrators.
