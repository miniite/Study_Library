---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_34900a/01_1_Define_standards_for_integration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for interoperability and usability - 1. Define standards for integration

[← overview](<_index.md>) · [2. Utilize open interfaces and open data formats →](<02_2_Utilize_open_interfaces_and_open.md>) · section 1/4 of [Best practices for interoperability and usability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Best practices for interoperability and usability on Azure Databricks: define integration standards, use open interfaces and APIs, and simplify the user experience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use standard and reusable integration patterns for external integration

Integration standards are important because they provide guidelines for how data should be represented, exchanged, and processed across different systems and applications. These standards help ensure that data is compatible, high quality, and interoperable across various sources and destinations.

Databricks comes with a comprehensive [REST API](https://docs.databricks.com/api/workspace/introduction) that allows you to programmatically manage nearly all aspects of the platform. The REST API server runs in the control plane and provides a unified endpoint for managing the Azure Databricks platform.

The REST API provides the lowest level of integration that can always be used. However, the preferred way to integrate with Azure Databricks is to use higher level abstractions such as the [Databricks SDKs](<../../23_Developers/sdks.md>) or [CLI tools](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). CLI tools are shell-based and allow easy integration of the Databricks platform into CI/CD and MLOps workflows.

### Use optimized connectors to ingest data sources into Databricks

Azure Databricks offers a variety of ways to help you ingest data into Delta Lake.

- Databricks provides [optimized connectors for stream messaging services](https://learn.microsoft.com/en-us/azure/databricks/ingestion/) such as Apache Kafka for near-real time data ingestion of data.
- Databricks provides built-in integrations to [many cloud-native data systems](<../../06_Data_guides/query_federation.md>) and extensible JDBC support to connect to other data systems.
- One option for integrating data sources without ETL is [Lakehouse Federation](<../../06_Data_guides/query_federation.md>). Lakehouse Federation is the query federation platform for Databricks. The term query federation describes a collection of features that allow users and systems to run queries against multiple data sources without having to migrate all the data into a unified system. Databricks uses Unity Catalog to manage query federation. Unity Catalog's data governance and data lineage tools ensure that data access is managed and audited for all federated queries run by users in your Databricks workspaces.

  Note

  Any query in the Databricks platform that uses a Lakehouse Federation source is sent to that source. Make sure the source system can handle the load. Also, be aware that if the source system is deployed in a different cloud region or cloud, there is an egress cost for each query.

  Consider offloading access to underlying databases via [materialized views](<../../07_Data_Engineering/materialized_views.md>) to avoid high/concurrent loads on operational databases and reduce egress costs.

### Use certified partner tools

Organizations have different needs, and no single tool can meet them all. [Partner Connect](<../../24_Technology_partners/partner_connect.md>) allows you to explore and easily integrate with our partners, who cover all aspects of Databricks: data ingestion, preparation and transformation, BI and visualization, machine learning, data quality, and more. Partner Connect allows you to create trial accounts with selected Databricks technology partners and connect your Azure Databricks workspace to partner solutions from the Azure Databricks UI. Try partner solutions using your data in the Databricks platform, and then adopt the solutions that best meet your business needs.

### Reduce complexity of data engineering pipelines

Investing in reducing the complexity of data engineering pipelines enables scalability, agility and flexibility to be able to expand and innovate faster. Simplified pipelines make it easier to manage and adapt all of the operational needs of a data engineering pipeline: task orchestration, cluster management, monitoring, data quality, and error handling.

Lakeflow pipelines extend Apache Spark™ Declarative Pipelines (SDP), a framework for building reliable, maintainable, and testable data processing pipelines. You define the transformations you want to perform on your data, and Lakeflow pipelines handle task orchestration, cluster management, monitoring, data quality, and error handling. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>).

[Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) incrementally and efficiently processes new data files as they arrive in cloud storage. It can reliably read data files from cloud storage. An important aspect of both Lakeflow pipelines and Auto Loader is their declarative nature: Without them, one must build complex pipelines that integrate different cloud services - such as a notification service and a queuing service - to reliably read cloud files based on events and to reliably combine batch and streaming sources.

Auto Loader and Lakeflow pipelines reduce system dependencies and complexity and greatly improve the interoperability with the cloud storage and between different paradigms such as batch and streaming. As a side effect, the simplicity of the pipelines increases the usability of the platform.

### Use infrastructure as code (IaC) for deployments and maintenance

HashiCorp Terraform is a popular open source tool for creating safe and predictable cloud infrastructure across several cloud providers. See [Operational Excellence: Use Infrastructure as code for deployments and maintenance](<../best_practices_32ca30/_index.md>)
