---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_profile/04_Access_the_query_profile"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query profile - Access the query profile

[← Performance insights](<03_Performance_insights.md>) · [overview ↑](<_index.md>) · section 4/4 of [Query profile](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use query profiles to troubleshoot poorly performing queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can also access the query profile in the following parts of the UI:

- **From the SQL editor**: During and after query execution, a link near the bottom of the page displays the time elapsed and number of rows returned. Click that link to open the **query details** panel. Click **See query profile**.

  ![Open query history from editor output](<../../_media/elapsed_time_9ad303_4487ad.png>)

  Note

  If you have the [new SQL editor](<../sql_editor.md>) enabled (Public Preview), your link appears as it does in a notebook.
- **From a notebook**: If your notebook is attached to a SQL warehouse or serverless compute, you can access the query profile using the link under the cell that contains the query. Click **See performance** to open the run history. Click a statement to open the **query details** panel.

  ![Open query history notebook output](<../../_media/see_performance_3f4916_77bafe.png>)
- **From the Lakeflow pipelines UI**: You can access the query history and profile from the **Query History** tab in the pipeline UI. See [Access query history for pipelines](<../../07_Data_Engineering/query_history.md>).
- **From the jobs UI**: You can access query profiles for jobs run on SQL warehouses and serverless compute. For jobs run on serverless compute, see [View query details for job runs](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) to learn how to view query details in the jobs UI.

## Next steps

- Learn about accessing query metrics using the [query history API](https://docs.databricks.com/api/workspace/queryhistory)
- Learn more about [query history](<../query_history.md>)
