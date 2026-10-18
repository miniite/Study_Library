---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/query_history"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access query history for pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/query-history)

<!-- explainer:start -->
> **From Microsoft Learn** - Access query history and query profiles for Lakeflow pipeline runs to debug queries, identify performance bottlenecks, and optimize pipeline runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/query-history](https://learn.microsoft.com/en-us/azure/databricks/ldp/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query history and query profiles for pipeline runs help you debug queries, identify performance bottlenecks, and optimize pipeline runs. This information is available from the query history page, the pipeline monitoring page, and the Lakeflow Pipelines Editor.

## Review query history for pipeline updates

For all ETL pipelines, both triggered and continuous, a query statement appears in the [query history](<../09_Data_warehousing/query_history.md>) when the materialized views and streaming tables are updated. There is one `REFRESH` statement for every flow execution that updates a target table. You can use the **Compute** filter on the query history page to show only queries processed using pipeline compute. See [Query history](<../09_Data_warehousing/query_history.md>) to learn more about the query history UI.

To access query details, follow these steps:

1. Click ![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) **Query History** in the sidebar.
2. Select the **Pipeline compute** option from the **Compute** drop-down filter to show only pipelines.

   You can also filter by user, time, status, and other features of the query or update.
3. Click a query statement to view summary details like the duration of the query and aggregated metrics. See [View query details](<../09_Data_warehousing/query_history.md#query-details>).
4. Click **See query profile** to open the query profile. See [Query profile](<../09_Data_warehousing/query_profile/_index.md>) for details about the query profile. You can open the query profile while the pipeline is running or after the run is complete.
5. Optionally, use the links in the **Query Source** section to open the related pipeline monitoring page.

![The query history page, filtered to pipeline compute.](<../_media/query_history_8c0c6e_04999e.png>)

## Access query history from the pipeline monitoring page

From the [pipeline monitoring page](<monitoring_ui/_index.md>), click the **Performance** tab near the bottom of the screen to access the history for your pipeline. You can view the query details pane and profile by clicking on a statement while the pipeline is running or after the run is complete.

## Access query history from the Lakeflow Pipelines Editor

When you are [editing a pipeline](<multi_file_editor/_index.md>), you can access the query history from the **Performance** tab on the bottom pane. If you first select a table, the query history is scoped to that table.

Each item in the list corresponds to the execution of a [flow](<flows.md>) defined in your code. There is one statement per table unless several flows write to the same table.

- You can filter this list by dataset name to find the statements for flows that write to that table.
- This list shows up to 1,000 statements. If your pipeline has more statements, you can click **View all in query history** to see the full list of statements on the Query history page, filtered by the latest Pipeline run ID.
- By default, you can see the duration and metrics for reads and writes. You can click a REFRESH statement in the list to view further metrics and the query profile for the flow.
- The metrics and query profiles are available both while the pipeline is running or after the run is complete.

To learn more about the details available in this view, see [View query details](<../09_Data_warehousing/query_history.md#query-details>).

## Limitations

- Provisioning and queued time is not available.
