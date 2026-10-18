---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure environment variables for serverless jobs

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure environment variables for application code that runs in serverless Lakeflow Jobs tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Environment variables provide deployment-specific configuration to application code in serverless Lakeflow Jobs tasks. Define named environment variable entries on a job, then select an entry for each task that needs it.

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Environment variables in Lakeflow Jobs** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

These environment variables apply to serverless jobs only. Serverless compute doesn't support init scripts. If your workload runs on classic compute, see [Set and use environment variables with init scripts](<../../18_Compute/environment_variables.md>).

## Sections (read in order)

1. [How environment variables work](<01_How_environment_variables_work.md>)
2. [Use `.env` files](<02_Use_env_files.md>)
3. [Use secrets](<03_Use_secrets.md>)
4. [Configure environment variables with the Jobs API](<04_Configure_environment_variables_wi.md>)
