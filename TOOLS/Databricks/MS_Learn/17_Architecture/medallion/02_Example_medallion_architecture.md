---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/medallion/02_Example_medallion_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is the medallion lakehouse architecture? - Example medallion architecture

[← Medallion architecture as a data design pattern](<01_Medallion_architecture_as_a_data_d.md>) · [Ingest raw data to the bronze layer →](<03_Ingest_raw_data_to_the_bronze_laye.md>) · section 2/5 of [What is the medallion lakehouse architecture?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use the medallion architecture to create a reliable and optimized data architecture and maximize the usability of data in a lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example of a medallion architecture shows bronze, silver, and gold layers for use by a business operations team. Each layer is stored in a different schema of the ops catalog.

![Medallion architecture bronze, silver, and gold layers](<../../_media/medallion_architecture_24d67b_4a70a8.png>)

- **Bronze layer** (`ops.bronze`): Ingests raw data from cloud storage, Kafka, and Salesforce. No data cleanup or validation is performed here.
- **Silver layer** (`ops.silver`): Data cleanup and validation are performed in this layer.
  - Data about customers and transactions is cleaned by dropping nulls and quarantining invalid records. These datasets are joined into a new dataset called `customer_transactions`. Data scientists can use this dataset for predictive analytics.
  - Similarly, accounts and opportunity datasets from Salesforce are joined to create `account_opportunities`, which is enhanced with account information.
  - The `leads_raw` data is cleaned in a dataset called `leads_cleaned`.
- **Gold layer** (`ops.gold`): This layer is designed for business users. It contains fewer datasets than silver and bronze.
  - `customer_spending`: Average and total spend for each customer.
  - `account_performance`: Daily performance for each account.
  - `sales_pipeline_summary`: Information about the end-to-end sales pipeline.
  - `business_summary`: Highly aggregated information for the executive staff.
