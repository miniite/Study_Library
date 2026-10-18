---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/introduction/06_DevOps_CI_CD_and_task_orchestratio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/introduction/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks? - DevOps, CI/CD, and task orchestration

[← Data governance and secure data sharing](<05_Data_governance_and_secure_data_sh.md>) · [overview ↑](<_index.md>) · section 6/6 of [What is Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn what the Azure Databricks Data + AI Platform is.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/introduction/](https://learn.microsoft.com/en-us/azure/databricks/introduction/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The development lifecycles for ETL pipelines, ML models, and analytics dashboards each present their own unique challenges. Azure Databricks allows all of your users to leverage a single data source, which reduces duplicate efforts and out-of-sync reporting. By additionally providing a suite of common tools for versioning, automating, scheduling, deploying code and production resources, you can simplify your overhead for monitoring, orchestration, and operations.

[Jobs](<../../07_Data_Engineering/jobs.md>) schedule Azure Databricks notebooks, SQL queries, and other arbitrary code. [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) allow you to define, deploy, and run Databricks resources such as jobs and pipelines programmatically. [Git folders](<../../23_Developers/repos.md>) let you sync Azure Databricks projects with a number of popular git providers.

For CI/CD best practices and recommendations, see [CI/CD workflows on Databricks](<../../23_Developers/flows/_index.md>) and [Developer best practices on Databricks](<../../23_Developers/best_practices/_index.md>). For a complete overview of tools for developers, see [Develop on Databricks](<../../23_Developers/developers/_index.md>).

## Real-time and streaming analytics

Azure Databricks leverages Apache Spark Structured Streaming to work with streaming data and incremental data changes. Structured Streaming integrates tightly with Delta Lake, and these technologies provide the foundations for both Lakeflow pipelines and Auto Loader. See [Structured Streaming concepts](<../../22_Apache_Spark/concepts.md>).

## Online transactional processing

Lakebase is an online transactional processing (OLTP) database that is fully integrated with the Databricks Data + AI Platform. This fully managed Postgres database allows you to create and manage OLTP databases stored in Azure Databricks-managed storage. See [Lakebase Postgres](<../../08_Lakebase_Postgres/projects.md>).
