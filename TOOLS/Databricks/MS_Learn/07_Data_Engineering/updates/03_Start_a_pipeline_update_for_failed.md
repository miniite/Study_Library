---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/03_Start_a_pipeline_update_for_failed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - Start a pipeline update for failed tables

[← Pipeline refresh semantics](<02_Pipeline_refresh_semantics.md>) · [Start a pipeline update to clear selective streaming flows' checkpoints →](<04_Start_a_pipeline_update_to_clear_s.md>) · section 3/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a pipeline update fails because of errors in one or more tables in the pipeline graph, you can start an update of only failed tables and any downstream dependencies.

Note

Excluded tables are not refreshed, even if they depend on a failed table.

To update failed tables, on the pipeline monitoring page, click **Refresh failed tables**.

To update only selected failed tables from the pipeline monitoring page:

1. Click ![Button Down](<../../_media/button_down_fd54f0_044ca6.png>) next to the **Refresh failed tables** button and click **Select tables for refresh**. The **Select tables for refresh** dialog appears.
2. To select the tables to refresh, click each table. The selected tables are highlighted and labeled. To remove a table from the update, click the table again.
3. Click **Refresh selection**.

   Note

   The **Refresh selection** button displays the number of selected tables in parentheses.

To reprocess data already ingested for the selected tables, click ![Blue Down Caret](<../../_media/down_caret_blue_c2ce77_1e0295.png>) next to the **Refresh selection** button and click **Full Refresh selection**.
