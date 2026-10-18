---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline limitations

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow pipelines limitations: concurrent update and source-file limits, identity column restrictions, time travel and Iceberg constraints, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/limitations](https://learn.microsoft.com/en-us/azure/databricks/ldp/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations are important to know as you develop pipelines:

- An Azure Databricks workspace is limited to 1,000 concurrent pipeline updates. The number of datasets that a single pipeline can contain is limited to 1,000, but a pipeline update might run out of memory or other resources before reaching that limit. The useful limit is determined by the pipeline configuration and workload complexity. For resource limits, see [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
- The configuration of a pipeline includes references to source files and folders.

  - If the configuration references *only* individual notebooks or files, the limit per pipeline is 100 source files.
  - If the configuration includes folders, you can include up to 50 source entries made up of files or folders.

    Referencing a folder indirectly references the files within that folder. In this case, the limit on the number of files referenced (directly or indirectly) is 1000.

  If you need more than 100 source files, organize them into folders. To learn how to use folders to contain source files, see [Pipeline asset browser](<multi_file_editor/_index.md>) in the Lakeflow pipeline editor.
- Pipeline datasets can be defined only once. Because of this, they can be the target of only a single operation across all pipelines. The exception is streaming tables with append flow processing, which allows you to write to the streaming table from multiple streaming sources. See [Default flows and append flows](<flows.md#append-flows>).
- Identity columns have the following limitations. To learn more about identity columns in Delta tables, see [Identity columns](<../21_Tables/generated_columns/_index.md>).

  - Identity columns are not supported with tables that are the target of [AUTO CDC](<cdc/_index.md>) processing.
  - Identity columns might be recomputed during updates to a materialized views. Because of this, Databricks recommends using identity columns in pipelines only with streaming tables.
- By default, materialized views and streaming tables can be accessed only by Azure Databricks clients and applications. To make them accessible to external systems, see [Access materialized views and streaming tables using external systems](<external_access.md>).
- There are limitations for the Databricks compute required to run and query Unity Catalog pipelines. See the [Requirements](<unity_catalog/_index.md>) for pipelines that publish to Unity Catalog.
- Delta Lake time travel queries are supported only with streaming tables, and are *not* supported with materialized views. See [Work with table history](<../21_Tables/history/_index.md>).
- The `pivot()` function is not supported. The `pivot` operation in Spark requires the eager loading of input data to compute the output schema. This capability is not supported in pipelines.
- A pipeline's run-as identity can be an account group, but the group must be an account group that is assigned to the workspace. Workspace-local groups cannot be used as a run-as identity, and neither can the broad built-in groups `admins`, `users`, and `account users`. See [Set the run-as identity to a group](<configure_pipeline/_index.md>).

For Lakeflow pipelines resource quotas, see [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
