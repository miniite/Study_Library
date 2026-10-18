---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/01_What_is_a_pipeline_update"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - What is a pipeline update?

[← overview](<_index.md>) · [Pipeline refresh semantics →](<02_Pipeline_refresh_semantics.md>) · section 1/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create a pipeline and are ready to run it, you start an *update*. A pipeline update does the following:

- Starts a cluster with the correct configuration.
- Discovers all the defined tables and views and checks for any analysis errors such as invalid column names, missing dependencies, and syntax errors.
- Creates or updates tables and views with the most recent data available.

Using a [dry run](#validate-update), you can check for problems in a pipeline's source code without waiting for tables to be created or updated. This feature is useful when developing or testing pipelines because it lets you find and fix errors in your pipeline, such as incorrect table or column names.

## How are pipeline updates triggered?

Use one of the following options to start pipeline updates:

| Update trigger | Details |
| --- | --- |
| Manual | You can manually trigger pipeline updates from the Lakeflow Pipelines Editor, or the pipelines list. See [Manually trigger a pipeline update](#trigger-manual). |
| Scheduled | You can schedule updates for pipelines using jobs. See [Pipeline task for jobs](<../pipeline/_index.md>). |
| Programmatic | You can programmatically trigger updates using third-party tools, APIs, and CLIs. See [Run pipelines in a workflow](<../workflows.md>) and [pipeline REST API](https://docs.databricks.com/api/workspace/pipelines). |

## Manually trigger a pipeline update

Use one of the following options to manually trigger a pipeline update:

- Run the full pipeline, or a subset of the pipeline (a single source file, or a single table), from the Lakeflow Pipelines Editor. For more information, see [Run pipeline code](<../multi_file_editor/_index.md>).
- Run the full pipeline from the **Jobs & Pipelines** list. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) in the same row as the pipeline in the list.
- From the pipeline monitoring page, click the ![LDP Start Icon](<../../_media/dlt_start_button_3d3a0b_3b356d.png>) button.

Note

The default behavior for manually triggered pipeline updates is to refresh all datasets defined in the pipeline.
