---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_profile/01_Requirements_View_a_query_profile"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query profile - Requirements + View a query profile

[← overview](<_index.md>) · [View query profile details →](<02_View_query_profile_details.md>) · section 1/4 of [Query profile](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use query profiles to troubleshoot poorly performing queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To view a query profile, you must either be the owner of the query or you must have at least CAN MONITOR [permission](<../../26_Security_compliance/access_control/_index.md>) on the SQL warehouse that executed the query.

You can view the query profile from the query history using the following steps:

1. Click ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) **Query History** in the sidebar.
2. Click the name of a query. A query details panel appears on the right side of the screen.

   ![Query execution summary simple view](<../../_media/query_profile_summary_1a9438_3e210d.png>)

   The query summary includes:

   - **Query status:** The query is tagged with its current status: **Queued**, **Running**, **Finished**, **Failed**, or **Cancelled**.
   - **User and compute details:** See the username, compute type, and runtime details for this query run.
   - **ID:** This is the universally unique identifier (UUID) associated with the given query execution.
   - **Query statement:** This section includes the complete query statement. If the query is too long to be shown in the preview, click **... more lines** to view the full text.
   - **Query metrics:** Popular metrics for query analysis are shown under the query text. The filter icons that appear with some metrics indicate the percent of data pruned during scanning.
   - **See query profile:** A preview of the query profile directed acyclic graph (DAG) is shown in this summary. This can be helpful for quickly estimating query complexity and execution flow. Click **See query profile** to open the detailed DAG.
   - **See longest operators for this query:** Click this button to open the **Top operators** panel. This panel shows the longest running operators in the query.
   - **Query wall-clock duration:** The total elapsed time between the start of scheduling and the end of the query execution is provided as a summary. A detailed breakdown of scheduling, query optimization and file pruning, and execution time appears below the summary.
   - **Query source:** Click on the name of the listed object to go to the query source.
   - **Aggregated task time:** View the combined time it took to execute the query across all cores of all nodes. It can be significantly longer than the wall-clock duration if multiple tasks are excuted in parallel. It can be shorter than the wall-clock duration if tasks waited for available nodes.
   - **Input/Output (IO):** View details about the data read and written during the query execution.
3. Click **See query profile**. A **Details** panel opens on the right side of the screen.

   ![Query profile details.](<../../_media/query_profile_details_f7ca5d_bfb1d0.png>)

   Note

   If **Query profile is not available** is displayed, no profile is available for this query. A query profile is not available for queries that run from the [query cache](<../query_caching.md>). To circumvent the query cache, make a trivial change to the query, such as changing or removing the `LIMIT`.
