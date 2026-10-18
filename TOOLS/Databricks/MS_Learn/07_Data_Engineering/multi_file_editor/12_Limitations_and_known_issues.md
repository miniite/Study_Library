---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/12_Limitations_and_known_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Limitations and known issues

[← Monitoring pipelines](<11_Monitoring_pipelines.md>) · [FAQ →](<13_FAQ.md>) · section 12/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

See the following limitations and known issues for the ETL pipeline editor:

1. The workspace browser sidebar does not focus on the pipeline if you start by opening a file in the `explorations` folder or a notebook, as these files or notebooks are not part of the pipeline source code definition.

   To enter the pipeline focus mode in the workspace browser, open a file associated with the pipeline.
2. Data previews are not supported for regular views.
3. Python modules are not found from within a UDF, even if they are in your root folder or are on your `sys.path`. You can access these modules by appending the path to the `sys.path` from within the UDF, for example: `sys.path.append(os.path.abspath(“/Workspace/Users/path/to/modules”))`
4. `%pip install` is not supported from files (the default asset type with the new editor). You can add dependencies in settings. See [Pipeline environment](#dependencies).

   Alternately, you can continue to use `%pip install` from a notebook associated with a pipeline, in its source code definition.
