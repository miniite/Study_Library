---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/scope/02_Domains_of_the_platform_framework"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The scope of the Databricks platform - Domains of the platform framework

[← A modern data and AI platform framework + Personas of the platform framework](<01_A_modern_data_and_AI_platform_fram.md>) · [The scope of the Databricks Platform →](<03_The_scope_of_the_Databricks_Platfo.md>) · section 2/3 of [The scope of the Databricks platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - The scope of the Azure Databricks platform: the data team personas it serves and the layers spanning ETL, analytics, AI, and data warehousing on the lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The platform consists of multiple domains:

- **Storage:** In the cloud, data is mainly stored in scalable, efficient, and resilient object storage on cloud providers.
- **Governance:** Capabilities around data governance, such as access control, auditing, metadata management, lineage tracking, and monitoring for all data and AI assets.
- **AI engine:** The AI engine provides AI capabilities for the whole platform.
- **Ingest and transform:** The capabilities for ETL workloads.
- **Advanced analytics, ML, and AI:** All capabilities around machine learning, AI, and also streaming analytics.
- **Data warehouse:** The domain supporting DWH and BI use cases.
- **Operational Database:** Capabilities and services around operational databases like OLTP databases (online transaction processing), key-value stores, etc.
- **Automation:** Workflow management for data processing, machine learning, analytics pipelines, including CI/CD and MLOps support.
- **ETL and Data science tools:** The front-end tools that data engineers, data scientists and ML engineers primarily use for work.
- **BI tools:** The front-end tools that BI analysts primarily use for work.
- **Data and AI apps** Tools that build and host applications that use the data managed by the underlying platform and leverage its analytics and AI capabilities in a secure and governance-compliant manner.
- **Collaboration**: Capabilities for data sharing between two or more parties.
