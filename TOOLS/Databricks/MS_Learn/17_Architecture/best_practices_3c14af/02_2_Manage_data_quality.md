---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_3c14af/02_2_Manage_data_quality"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliability - 2. Manage data quality

[← 1. Design for failure](<01_1_Design_for_failure.md>) · [3. Design for autoscaling →](<03_3_Design_for_autoscaling.md>) · section 2/4 of [Best practices for reliability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Best practices for reliability on Azure Databricks: design for failure, use ACID Delta Lake storage, autoscale workloads, automate recovery, and test resilience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use a layered storage architecture

Curate data by creating a layered architecture and ensuring that data quality increases as data moves through the layers. This pattern is known as the medallion architecture. A common layering approach is:

- **Raw layer (bronze):** Source data gets ingested into the lakehouse into the first layer and should be persisted there. When all downstream data is created from the raw layer, it is possible to rebuild subsequent layers from this layer as needed. Use external tables for bronze layer data to preserve raw data even if tables are dropped.
- **Curated layer (silver):** The purpose of the second layer is to hold cleansed, refined, filtered and aggregated data. The goal of this layer is to provide a solid, reliable foundation for analysis and reporting across all roles and functions. Use managed tables with schema enforcement and data quality checks.
- **Final layer (gold):** The third layer is built around business or project needs. It provides a different view as data products to other business units or projects, preparing data around security needs (such as anonymized data) or optimizing for performance (such as with pre-aggregated views). The data products in this layer are considered as the truth for the business. Use managed tables with business logic validation and SLA guarantees.

The final layer should contain only high quality data and be fully trusted from a business perspective.

**Implementation considerations**:

- Use Unity Catalog schemas to organize bronze, silver, and gold layers (for example, `sales.bronze_transactions`, `sales.silver_transactions`, `sales.gold_metrics`)
- Configure Delta Lake table properties like `delta.enableChangeDataFeed` to track changes between layers
- Enable auto optimization to maintain optimal file sizes as data progresses through layers
- Implement incremental processing using Delta Live Tables or Structured Streaming for efficient layer updates
- Establish clear data quality expectations at each layer boundary

For detailed medallion architecture implementation guidance, see [Design medallion architecture](<../delta_lake/_index.md>).

### Improve data integrity by reducing data redundancy

Copying or duplicating data creates data redundancy and leads to loss of integrity, loss of data lineage, and often different access permissions. This reduces the quality of the data in Databricks.

A temporary or disposable copy of data is not harmful in itself - it is sometimes necessary to increase agility, experimentation, and innovation. However, when these copies become operational and are regularly used to make business decisions, they become data silos. When these data silos become out of sync, it has a significant negative impact on data integrity and quality, raising questions such as “Which data set is the master?” or “Is the data set current?

### Actively manage schemas

Uncontrolled schema changes can lead to invalid data and failing jobs that use these data sets. Azure Databricks has several methods to validate and enforce the schema:

- Delta Lake supports schema validation and schema enforcement by automatically handling schema variations to prevent the insertion of bad records during ingestion. See [Schema enforcement](<../../21_Tables/schema_enforcement.md>).
- [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) detects the addition of new columns as it processes your data. By default, the addition of a new column causes your streams to stop with an `UnknownFieldException`. Auto Loader supports several modes for [schema evolution](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema).

### Use constraints and data expectations

Delta tables support standard SQL constraint management clauses that ensure that the quality and integrity of data added to a table is automatically checked. When a constraint is violated, Delta Lake throws an `InvariantViolationException` error to signal that the new data can't be added. See [Constraints on Azure Databricks](<../../21_Tables/constraints.md>).

To further improve this handling, Lakeflow pipelines support expectations: Expectations define data quality constraints on the contents of a data set. An expectation consists of a description, an invariant, and an action to be taken if a record violates the invariant. Expectations on queries use Python decorators or SQL constraint clauses. See [Manage data quality with pipeline expectations](<../../07_Data_Engineering/expectations/_index.md>).

### Take a data-centric approach to machine learning

A guiding principle that remains at the core of the AI vision for the Databricks Data + AI Platform is a data-centric approach to machine learning. As AI becomes more prevalent, this perspective remains just as important.

The core components of any ML project can simply be thought of as data pipelines: Feature engineering, training, model deployment, inference, and monitoring pipelines are all data pipelines. As such, operationalizing an ML solution requires merging data from prediction, monitoring, and feature tables with other relevant data. Fundamentally, the easiest way to achieve this is to develop AI-powered solutions on the same platform used to manage production data. See [Data-centric MLOps and LLMOps](https://www.databricks.com/resources/ebook/the-big-book-of-mlops)
