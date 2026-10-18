---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_file_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a file-processing pipeline with the FILE type

**Learn page, split into 3 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a medallion pipeline that ingests SEC contract PDFs as FILE references, then parses, classifies, and extracts fields with AI functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **File type** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

In this tutorial, you build a medallion system with Lakeflow pipeline that processes unstructured documents end to end. This example uses the `samples.sec.contracts` sample dataset, a collection of SEC-filed legal agreements stored as PDFs in a Unity Catalog volume.

The pipeline ingests the PDFs as managed `FILE` references with Auto Loader, parses each document with AI functions, classifies it into an agreement type, and extracts structured fields for each type.

For the type reference, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type).

In this tutorial, you will:

- Incrementally ingest contract PDFs from a volume as managed `FILE` references with Auto Loader.
- Parse each document with [`ai_parse_document` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) and classify it with [`ai_classify` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify).
- Extract structured fields for each agreement type with [`ai_extract` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract).

The result is a medallion-style pipeline: bronze (raw managed `FILE` references), silver (parsed and classified documents), and gold (extracted fields per agreement type). See [What is the medallion lakehouse architecture?](<../../17_Architecture/medallion/_index.md>) for more information. The bronze layer is a [streaming table](<../streaming_tables.md>) that incrementally ingests files, and the silver and gold layers are [materialized views](<../materialized_views.md>) that recompute only when their inputs change.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create the file-processing pipeline](<02_Create_the_file_processing_pipelin.md>)
3. [Additional resources](<03_Additional_resources.md>)
