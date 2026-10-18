---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/guiding_principles/04_Adopt_an_organization_wide_data_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guiding principles - Adopt an organization-wide data and AI governance strategy

[← Democratize value creation through self-service](<03_Democratize_value_creation_through.md>) · [Encourage open interfaces and open formats →](<05_Encourage_open_interfaces_and_open.md>) · section 4/6 of [Guiding principles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Guiding principles for a Databricks well-architected platform: curate trusted data products, eliminate silos, democratize AI, and build an open lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data is a critical asset of any organization, but you cannot give everyone access to all data. Data access must be actively managed. Access control, auditing, and lineage-tracking are key for the correct and secure use of data.

![Adopt an organization-wide data and AI governance strategy.](<../../_media/gp_organization_data_governance_d74c80_564b1a.png>)

Data governance is a broad topic that covers the following dimensions:

- **Data quality**

  The most important prerequisite for correct and meaningful reports, analysis results, and models is high-quality data. Quality assurance (QA) needs to exist around all pipeline steps. Examples of how to implement this include having data contracts, meeting SLAs, keeping schemas stable, and evolving them in a controlled way.
- **Data catalog**

  Another important aspect is data discovery: Users of all business areas, especially in a self-service model, must be able to discover relevant data easily. Therefore, a lakehouse needs a data catalog that covers all business-relevant data. The primary goals of a data catalog are as follows:

  - Ensure the same business concept is uniformly called and declared across the business. You might think of it as a semantic model in the curated and the final layer.
  - Track the data lineage precisely so that users can explain how these data arrived at their current shape and form.
  - Maintain high-quality metadata, which is as important as the data itself for proper use of the data.
- **Access control**

  As the value creation from the data in the lakehouse happens across all business areas, the lakehouse must be built with security as a first-class citizen. Companies might have a more open data access policy or strictly follow the principle of least privileges. Independent of that, data access controls must be in place in every layer. It is important to implement fine-grade permission schemes from the very beginning (column- and row-level access control, role-based or attribute-based access control). Companies can start with less strict rules. But as the lakehouse platform grows, all mechanisms and processes for a more sophisticated security regime should already be in place. Additionally, all access to the data in the lakehouse must be governed by audit logs from the get-go.
