---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_billing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor the cost of serverless compute

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to analyze the billable usage system to monitor the cost of serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to use the billable usage system table to monitor the cost of your serverless compute usage.

You can monitor the usage of serverless compute for notebooks and jobs by querying the billable usage system table (`system.billing.usage`), which includes user and workload attributes related to serverless compute costs. The applicable fields include:

- The `identity_metadata` column includes the `run_as` field, which shows the user or service principal whose credentials were used to run the workload.
- The `usage_metadata` column has fields that describe the workload: `job_run_id`, `job_name`, `notebook_id`, and  `notebook_path`.

- The `custom_tags` column, which will include any tags inherited from serverless usage policies. See [Attribute usage with serverless usage policies](<../budget_policies.md>).

Note

Because of our distributed architecture, you might see multiple records associated with a given serverless compute workload in a given timeframe. For example, you might see multiple records with the same `job_id`, `job_run_id`, or `job_name` but with different DBU consumption values for each. The sum of these DBUs represents the hourly DBU consumption for a given job run in that timeframe.

## Sections (read in order)

1. [Additional features billed as serverless](<01_Additional_features_billed_as_serv.md>)
2. [Find a job or notebook in the UI](<02_Find_a_job_or_notebook_in_the_UI.md>)
3. [Use alerts to track serverless spend](<03_Use_alerts_to_track_serverless_spe.md>)
4. [Sample queries](<04_Sample_queries.md>)
