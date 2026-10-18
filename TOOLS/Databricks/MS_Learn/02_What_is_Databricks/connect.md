---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/connect/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks integrations overview

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/connect/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect Azure Databricks to data sources, BI, and developer tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/connect/](https://learn.microsoft.com/en-us/azure/databricks/getting-started/connect/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides integrations for connecting to an assortment of data sources and BI tools. In addition, with Databricks developer tools you can connect to Databricks from your local machine to automate workflows, build custom solutions, and more.

## Partner Connect

Partner Connect is a user interface that allows validated solutions to integrate more quickly and easily with your Databricks clusters and SQL warehouses.

For more information, see [What is Databricks Partner Connect?](<../24_Technology_partners/partner_connect.md>).

## Data sources

Databricks can read data from and write data to a variety of data formats such as CSV, [Delta Lake](<../21_Tables/delta/_index.md>), JSON, Parquet, XML, and other formats, as well as data storage providers such as Amazon S3, Google BigQuery and Cloud Storage, Snowflake, and other providers.

See [Data ingestion](<../24_Technology_partners/integrations.md#ingest>), [Connect to data sources and external services](<../06_Data_guides/connect.md>), and [Data format options](<../06_Data_guides/formats.md>).

## BI tools

Databricks has validated integrations with your favorite BI tools, including Power BI, Tableau, and others, allowing you to work with data through Databricks clusters and SQL warehouses, in many cases with low-code and no-code experiences.

For a comprehensive list, with connection instructions, see [BI and visualization](<../24_Technology_partners/integrations.md#bi>).

## Other ETL tools

In addition to access to all kinds of [data sources](#data-sources), Databricks provides integrations for ETL/ELT tools such as dbt, Prophecy, and Azure Data Factory; and data pipeline orchestration tools such as Airflow; and SQL database tools such as DataGrip, DBeaver, and SQL Workbench/J.

For connection instructions, see [Data preparation and transformation](<../24_Technology_partners/integrations.md#prep>) and [SQL connectors, libraries, drivers, APIs, and tools](<../23_Developers/sql_drivers_tools.md>).

## Databricks Apps

Databricks Apps enables developers to build and deploy secure data and AI applications directly on the Databricks platform, which eliminates the need for separate infrastructure. Apps run on the serverless platform and integrate with key platform services, including Unity Catalog for data governance, Databricks SQL for querying data, and OAuth for authentication.

For more information, see [Databricks Apps](<../19_Apps/databricks_apps.md>).

## Git folders

Databricks Git folders provide repository-level integration with your favorite Git providers, so you can develop code in a Databricks notebook and sync it with a remote Git repository. See [Azure Databricks Git folders](<../23_Developers/repos.md>).

## Developer tools

Databricks offers developer tools such as the Databricks CLI and Databricks Connect that allow you to programmatically run workflows and access Azure Databricks [compute](<../18_Compute/compute.md>), including [SQL warehouses](<../18_Compute/sql_warehouse.md>), and build custom solutions that integrate with Databricks in your favorite IDE.

For a comprehensive list of tools that support developers, see [Develop on Databricks](<../23_Developers/developers/_index.md>).
