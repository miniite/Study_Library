---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/power_bi_f0c200"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/power-bi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Power BI cheat sheet

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/power-bi)

<!-- explainer:start -->
> **From Microsoft Learn** - This page provides an overview of best practices when creating Power BI dashboards using Databricks data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/power-bi](https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/power-bi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides clear and opinionated guidance for efficiently managing your data in Power BI and Azure Databricks to optimize query performance and create efficient dashboards.

For a set of practical quickstarts demonstrating reference implementations of some of the best practices for using Power BI on Azure Databricks, see this [repository](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts).

## Connect Azure Databricks and Power BI

| Best practice | Impact | Docs |
| --- | --- | --- |
| Use Power BI parameters when connecting to different Azure Databricks environments | Allows flexibility when connecting to different Azure Databricks workspaces or different Azure Databricks SQL warehouses. | - [Connection parameters for Databricks](https://github.com/yati1002/Power-BI-DatabricksSQL-QuickStart-Samples/tree/main/01.%20Connection%20Parameters) |
| Use Azure Databricks publish to Power BI service functionality | Enables seamless catalog integration and data model sync without leaving the Azure Databricks UI. | - [Publish to the Power BI service from Azure Databricks](<service/_index.md>) |
| Use Azure Databricks Automatic Publishing to Power BI | Publish datasets from Unity Catalog to Power BI directly from data pipelines. | - [Power BI task for jobs](<../07_Data_Engineering/powerbi/_index.md>) |

## Choose the most appropriate storage mode

| Best practice | Impact | Docs |
| --- | --- | --- |
| Use DirectQuery for Fact tables and Dual for Dimension tables (not Import) | Generate more efficient SQL queries by using the most suitable storage mode. | - [Manage storage mode in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/02.%20Storage%20Modes) |
| Prefer DirectQuery over Import whenever possible | Allows you to maintain governance and audibility. | - [DirectQuery in PowerBI](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about) |
| Use composite models for mixed storage modes | Allows mixed usage of DirectQuery, Dual, Import mode tables, and Aggregation and Hybrid tables. | - [Composite models in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-composite-models) |
| Use hybrid tables for aggregated historical data with real-time data | Enables efficient in-memory queries. | - [Hybrid tables](https://learn.microsoft.com/en-us/power-bi/connect-data/service-dataset-modes-understand#hybrid-tables) |

## Optimize data access

| Best practice | Impact | Docs |
| --- | --- | --- |
| Use user-defined aggregations | Improves query performance over large DirectQuery semantic models by caching pre-aggregated data. | - [User-defined aggregations](https://learn.microsoft.com/en-us/power-bi/transform-model/aggregations-advanced) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/05.%20User-defined%20Aggregations) |
| Use automatic aggregations | Continuously optimizes DirectQuery semantic models by building aggregations based on Query History for maximum report performance. | - [Automatic aggregations](https://learn.microsoft.com/en-us/fabric/enterprise/powerbi/aggregations-auto) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/08.%20Automatic%20aggregations) |
| Use table partitioning or incremental refresh | Allows importing data faster and managing larger datasets, especially for very small, static, and performance-sensitive (less than 2 seconds) reports. | - [Tabular model partitions](https://learn.microsoft.com/en-us/analysis-services/tabular-models/create-and-manage-tabular-model-partitions?view=asallproducts-allversions) - [Incremental refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-overview) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/03.%20Logical%20Partitioning) |
| Add **Apply all slicers** and **Clear all slicers** buttons | Prevents unnecessary queries by leveraging query reduction settings when users interact with report filters. | - [Apply all slicers and Clear all slicers buttons](https://powerbi.microsoft.com/blog/deep-dive-into-the-new-apply-all-slicers-and-clear-all-slicers-buttons/). |
| Use **Assume referential integrity** when defining table relations if referential integrity has been validated in the upstream ingestion | Enables more efficient join strategies in SQL queries. | - [Set Assume referential integrity](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-assume-referential-integrity#setting-assume-referential-integrity) |
| For DirectQuery, check for query parallelization configuration settings and the following properties of Power BI semantic models:   - Maximum connections per data source - Maximum number of simultaneous evaluations - Maximum number of concurrent jobs - MaxParallelismPerQuery | Improves query parallelization and maximizes utilization of SQL warehouse to improve overall performance. | - [Query parallelization for Direct Query mode](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/power-up-your-bi-with-microsoft-power-bi-and-lakehouse-in-azure/ba-p/3816771) - [Maximum number of connections](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about#maximum-number-of-connections) - [Evaluate configuration settings](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-evaluation-configuration) - [Query parallelization for dataset performance](https://powerbi.microsoft.com/blog/query-parallelization-helps-to-boost-power-bi-dataset-performance-in-directquery-mode/) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/04.%20Query%20Parallelization) |

## Fine-tune your data model

| Best practice | Impact | Docs |
| --- | --- | --- |
| "Move left" transformations | Push core business logic closer to data sources so data is higher quality, faster, and cheaper to use. SQL views leverage the power of the Databricks SQL engine for more efficient report execution compared to PowerQuery transformations and DAX formulas. | - [What is a view?](<../06_Data_guides/views.md>) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/10.%20Pushdown%20Calculations) |
| If you must use DAX formulas, optimize DAX formulas and avoid large result sets. | Prevents inefficient calculations that lead to deteriorated performance | - [Best practices to improve model performance](https://powerbi.microsoft.com/blog/best-practice-rules-to-improve-your-models-performance/) |
| Avoid DAX calculated columns and calculated tables in semantic models and define this data directly in your Gold tables | Precomputed measures perform best in the Gold layer | - [Power analytics with the gold layer](<../17_Architecture/medallion/05_Power_analytics_with_the_gold_laye.md#power-analytics-with-the-gold-layer>) |
| Leverage calendar-based time intelligence | DirectQuery semantic models can execute time intelligence calculations far more efficiently, unlocking faster and more scalable reporting | - [Calendar-based time intelligence](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence#calendar-based-time-intelligence-preview) - [Quickstart](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/15.%20Calendar-based%20Time%20Intelligence) |

## Monitor performance and metrics

| Best practice | Impact | Docs |
| --- | --- | --- |
| Use Power BI Performance Analyzer to examine report element performance | Identifies the visualization that takes the most time to load and where the bottleneck is. | - [Use Performance Analyzer](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-performance-analyzer) |

## Additional resources

- [BI serving cheat sheet](https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/bi-serving)
- [SQL warehouse settings for BI workloads](<../18_Compute/bi_workload_settings.md>)
