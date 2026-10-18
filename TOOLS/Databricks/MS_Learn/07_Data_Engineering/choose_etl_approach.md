---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/choose_etl_approach"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/choose-etl-approach"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Choose an ETL approach on Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/choose-etl-approach)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare ETL approaches on Azure Databricks, including Lakeflow pipelines, dbt, Spark notebooks and jobs, and stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/choose-etl-approach](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/choose-etl-approach); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports several ways to build extract, transform, and load (ETL) pipelines. Databricks recommends Lakeflow pipelines, built on Apache Spark™ Declarative Pipelines (SDP), for most ETL workloads. If you already use dbt or Spark, those approaches work on Azure Databricks too.

## Available approaches

Each approach differs in how you define transformations and who manages dependencies, incremental processing, and orchestration. For background on the declarative and procedural models behind these approaches, see [Procedural vs. declarative data processing in Azure Databricks](<procedural_vs_declarative.md>).

| Approach | What it does | When to use it | Key constructs | Getting started |
| --- | --- | --- | --- | --- |
| Lakeflow pipelines (SDP) | You declare the tables and transformations, and the pipeline engine manages dependencies, incremental processing, and orchestration. | New batch and incremental ETL workloads. | streaming tables, materialized views, flows, `AUTO CDC`, `REPLACE WHERE` | [Lakeflow pipelines](<ldp.md>) |
| dbt on Azure Databricks | Runs your existing dbt models on Azure Databricks compute. | Your team already maintains a dbt project. | dbt models, dbt tasks in Lakeflow Jobs | [Tutorial: Create, run, and test dbt models locally](<../24_Technology_partners/dbt_core_tutorial/_index.md>) |
| Spark notebooks and jobs | Runs Spark code that you write in notebooks or scripts and orchestrate with Lakeflow Jobs. | Complex transformation logic that you want to express directly in Spark. | Spark DataFrames, notebooks, Lakeflow Jobs | [Lakeflow Jobs](<jobs.md>) |
| Stored procedures | Encapsulates procedural SQL logic that runs on a SQL warehouse. | Procedural SQL that you want to package and reuse. | `CREATE PROCEDURE`, SQL scripting | [CREATE PROCEDURE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-procedure) |

## Additional resources

- [Lakeflow pipelines](<ldp.md>)
- [Procedural vs. declarative data processing in Azure Databricks](<procedural_vs_declarative.md>)
- [When to use REPLACE WHERE vs. materialized views](<../09_Data_warehousing/replace_where_vs_materialized_views.md>)
- [Data engineering with Databricks](<data_engineering.md>)
- [Data engineering best practices](<best_practices_5fad8f.md>)
