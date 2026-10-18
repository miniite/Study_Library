---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_profile/02_View_query_profile_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query profile - View query profile details

[← Requirements + View a query profile](<01_Requirements_View_a_query_profile.md>) · [Performance insights →](<03_Performance_insights.md>) · section 2/4 of [Query profile](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use query profiles to troubleshoot poorly performing queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The detailed query profile includes summary metrics on the left side of the panel and a graph view of operators on the right.

### Explore query metrics

The left side of the query profile has the following tabs:

1. ![Details icon](<../../_media/query_details_icon_5eb694_9e3c04.png>) **Details**: Opens the **Details** panel which shows [query summary metrics](#summary).
2. ![Top operators icon](<../../_media/query_top_operators_icon_32e209_9d8778.png>) **Top operators:** Opens the **Top operators** panel which shows the most expensive operators used in your query. This can be useful for identifying optimization opportunities.
3. ![Query text icon](<../../_media/query_text_icon_a1213e_caa321.png>) **Query text:** Opens the **Query text** panel which shows the full text of the query.

Note

Some non-Photon operations are executed as a group and share common metrics. In this case, all operations have the same value as the parent operator for a given metric.

### Explore the DAG

The right half of the query profile shows the directed acyclic graph (DAG) of the query. The graph view shows metrics such as **Time spent**, **Memory peak**, and **Rows**. Click on each metric to change the reporting metric shown.

You can interact with the DAG in the following ways:

- Use the search bar to highlight different operators or columns.
- Zoom in or out focus on different parts of the DAG.
- Click on operators to show detailed metrics and descriptions. A panel on the right side of the graph shows operation details.

For Databricks SQL queries, you can also view the query profile in the Spark UI. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu near the top of the page, then click **Open in Spark UI**.

By default, metrics for some operations are hidden. These operations are unlikely to be the cause of performance bottlenecks. To see information for all operations, and to see additional metrics, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) at the top of the page, then click **Enable verbose mode**.

### Common operations

The most common operations are:

- **Scan**: Data was read from a datasource and output as rows.
- **Join**: Rows from multiple relations were combined (interleaved) into a single set of rows.
- **Union**: Rows from multiple relations that use the same schema were concatenated into a single set of rows.
- **Shuffle**: Data was redistributed or repartitioned. Shuffle operations are expensive with regard to resources because they move data between executors on the cluster.
- **Hash / Sort**: Rows were grouped by a key and evaluated using an aggregate function such as `SUM`, `COUNT`, or `MAX` within each group.
- **Filter**: Input is filtered according to a criteria, such as by a `WHERE` clause, and a subset of rows is returned.
