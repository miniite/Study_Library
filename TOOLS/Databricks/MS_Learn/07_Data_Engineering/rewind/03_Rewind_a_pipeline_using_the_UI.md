---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/rewind/03_Rewind_a_pipeline_using_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rewind and replay a pipeline - Rewind a pipeline using the UI

[← How rewind and replay work](<02_How_rewind_and_replay_work.md>) · [After a rewind →](<04_After_a_rewind.md>) · section 3/5 of [Rewind and replay a pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Rewind restores a Lakeflow pipeline to an earlier point in time so that you can fix a problem and reprocess only the affected data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The UI and Genie are the primary ways to use rewind. The UI lists the available rewind points and shows which datasets each one affects before you commit.

1. On your pipeline page, click the ![Chevron down icon.](<../../_media/chevrondownicon_7c099a_26a893.svg>) button next to **Run pipeline**, then click **Rewind pipeline**.
2. Select a rewind point, or use a shortcut such as **Rewind to yesterday** or **Rewind to the latest point**. Click **Next**.
3. Select which tables to include. Use the **Graph** view to select datasets in the pipeline graph, or the **List** view to select them from a table. Leave **Reset all checkpoints** selected (the default) to restore source offsets and operator state along with the table data, so the pipeline reprocesses from the rewind point. Clear it to restore the table data only, without reprocessing, for example when you want a table's contents restored but do not want to reprocess the affected data. This setting must be the same for a table and its upstreams, and it cannot be cleared for a flow that reads an external source such as Kafka or Auto Loader. Click **Next**.
4. Review the rewind point, the checkpoint setting, and the affected datasets, then click **Rewind**.

Start the pipeline to replay the data.

You can rewind repeatedly. Each rewind replaces the last, so you can recover from a failed replay by rewinding somewhere else.
