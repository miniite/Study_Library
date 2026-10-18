---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/scope/01_A_modern_data_and_AI_platform_fram"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The scope of the Databricks platform - A modern data and AI platform framework + Personas of the platform framework

[← overview](<_index.md>) · [Domains of the platform framework →](<02_Domains_of_the_platform_framework.md>) · section 1/3 of [The scope of the Databricks platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - The scope of the Azure Databricks platform: the data team personas it serves and the layers spanning ETL, analytics, AI, and data warehousing on the lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## A modern data and AI platform framework

To discuss the scope of the Databricks Data + AI Platform, it is helpful to first define a basic framework for the modern data and AI platform:

![Cloud data analytics framework.](<../../_media/scope_cloud_data_framework_bc540c_fba5d4.png>)

## Overview of the Databricks platform

The Databricks Data + AI Platform covers the complete modern data platform framework. It is built on the lakehouse architecture and powered by a data intelligence engine that understands the unique qualities of your data. It is an open and unified foundation for ETL, ML/AI, and DWH/BI workloads, and has Unity Catalog as the central data and AI governance solution.

The framework covers the primary data team members (personas) working with the applications in the framework:

- **Data engineers** provide data scientists and business analysts with accurate and reproducible data for timely decision-making and real-time insights. They implement highly consistent and reliable ETL processes to increase user confidence and trust in data. They ensure that data is well integrated with the various pillars of the business and typically follow software engineering best practices.
- **Data scientists** blend analytical expertise and business understanding to transform data into strategic insights and predictive models. They are adept at translating business challenges into data-driven solutions, be that through retrospective analytical insights or forward-looking predictive modeling. Leveraging data modeling and machine learning techniques, they design, develop, and deploy models that unveil patterns, trends, and forecasts from data. They act as a bridge, converting complex data narratives into comprehensible stories, ensuring business stakeholders not only understand but can also act upon the data-driven recommendations, in turn driving a data-centric approach to problem-solving within an organization.
- **ML engineers** (machine learning engineers) lead the practical application of data science in products and solutions by building, deploying, and maintaining machine learning models. Their primary focus pivots towards the engineering aspect of model development and deployment. ML Engineers ensure the robustness, reliability, and scalability of machine learning systems in live environments, addressing challenges related to data quality, infrastructure, and performance. By integrating AI and ML models into operational business processes and user-facing products, they facilitate the utilization of data science in solving business challenges, ensuring models don't just stay in research but drive tangible business value.
- **Business analysts** and **business users**: Business analysts provide stakeholders and business teams with actionable data. They often interpret data and create reports or other documentation for management using standard BI tools. They are typically the first point of contact for non-technical business users and operations colleagues for quick analysis questions. Dashboards and business apps delivered on the Databricks platform can be used directly by business users.
- **Apps Developer** create secure data and AI applications on the data platform and share those apps with business users.
- **Business partners** are important stakeholders in an increasingly networked business world. They are defined as a company or individuals with whom a business has a formal relationship to achieve a common goal, and can include vendors, suppliers, distributors, and other third-party partners. Data sharing is an important aspect of business partnerships, as it enables the transfer and exchange of data to enhance collaboration and data-driven decision-making.
