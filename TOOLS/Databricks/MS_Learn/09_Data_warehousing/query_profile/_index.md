---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_profile"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query profile

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use query profiles to troubleshoot poorly performing queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use a query profile to visualize the details of a query execution. The query profile helps you troubleshoot performance bottlenecks during the query's execution. For example:

- You can visualize each query operator and related metrics, such as the time spent, number of rows processed, rows processed, and memory consumption.
- You can identify the slowest part of a query execution at a glance and assess the impacts of modifications to the query.
- You can discover and fix common mistakes in SQL statements, such as exploding joins or full table scans.

## Sections (read in order)

1. [Requirements + View a query profile](<01_Requirements_View_a_query_profile.md>)
2. [View query profile details](<02_View_query_profile_details.md>)
3. [Performance insights](<03_Performance_insights.md>)
4. [Access the query profile](<04_Access_the_query_profile.md>)
