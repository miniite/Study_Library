---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_cloud"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Cloud

**Learn page, split into 9 sections** · `integration` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to dbt Cloud, a hosted service that helps data analysts and engineers productionize dbt deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

dbt (data build tool) is a development environment that enables data analysts and data engineers to transform data by simply writing select statements. dbt handles turning these select statements into tables and views. dbt compiles your code into raw SQL and then runs that code on the specified database in Azure Databricks. dbt supports collaborative coding patterns and best practices such as version control, documentation, and modularity.

dbt does not extract or load data. dbt focuses on the transformation step only, using a “transform after load” architecture. dbt assumes that you already have a copy of your data in your database.

This article focuses on dbt Cloud. dbt Cloud comes equipped with turnkey support for scheduling jobs, CI/CD, serving documentation, monitoring and alerting, and an integrated development environment (IDE).

A local version of dbt called dbt Core is also available. dbt Core enables you to write dbt code in the text editor or IDE of your choice on your local development machine and then run dbt from the command line. dbt Core includes the dbt Command Line Interface (CLI). The dbt CLI is free to use and open source. For more information, see [Connect to dbt Core](<../dbt.md>).

Because dbt Cloud and dbt Core can use hosted git repositories (for example, on GitHub, GitLab or BitBucket), you can use dbt Cloud to create a dbt project and then make it available to your dbt Cloud and dbt Core users. For more information, see [Creating a dbt project](https://docs.getdbt.com/docs/building-a-dbt-project/projects#creating-a-dbt-project) and [Using an existing project](https://docs.getdbt.com/docs/building-a-dbt-project/projects#using-an-existing-project) on the dbt website.

For a general overview of dbt, watch the following YouTube video (26 minutes).

## Sections (read in order)

1. [Connect to dbt Cloud using Partner Connect](<01_Connect_to_dbt_Cloud_using_Partner.md>)
2. [Connect to dbt Cloud manually](<02_Connect_to_dbt_Cloud_manually.md>)
3. [Tutorial - Step 1: Create and run models](<03_Tutorial_Step_1_Create_and_run_mod.md>)
4. [Tutorial - Step 2: Create and run more complex models](<04_Tutorial_Step_2_Create_and_run_mor.md>)
5. [Tutorial - Step 3: Create and run tests](<05_Tutorial_Step_3_Create_and_run_tes.md>)
6. [Tutorial - Step 4: Keep models fresh with materialized views and streaming tables](<06_Tutorial_Step_4_Keep_models_fresh.md>)
7. [Tutorial - Step 5: Clean up](<07_Tutorial_Step_5_Clean_up.md>)
8. [Next steps](<08_Next_steps.md>)
9. [Additional resources](<09_Additional_resources.md>)
