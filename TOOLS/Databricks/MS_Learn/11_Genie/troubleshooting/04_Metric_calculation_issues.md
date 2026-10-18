---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/04_Metric_calculation_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Metric calculation issues

[← Column comments not syncing from foreign tables](<03_Column_comments_not_syncing_from_f.md>) · [Incorrect time-based calculations →](<05_Incorrect_time_based_calculations.md>) · section 4/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The way that metrics are computed and rolled up can be arbitrarily complicated and encompass many business details that your agent doesn't understand. This can lead to incorrect reporting.

Try implementing one or more of the following solutions:

- Define your metrics as SQL expressions in the knowledge store. SQL expressions provide reusable, precise definitions for measures, filters, and dimensions that Genie can apply consistently. See [Define SQL expressions](<../tune_quality/_index.md>).
- If your metrics are aggregated from base tables, provide example SQL queries computing each roll-up value.
- If your metrics have been pre-computed and are sitting in aggregated tables, explain this in table comments. Specify valid aggregations for each metric if the metrics in that table can be further rolled up.
- If the SQL you're trying to generate is very complicated, try creating views that have already aggregated your metrics for your agent.
