---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_apply_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# create_auto_cdc_flow

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes)

<!-- explainer:start -->
> **From Microsoft Learn** - Process change data capture (CDC) data from a change data feed in Lakeflow pipelines with the `create_auto_cdc_flow()` Python function.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `create_auto_cdc_flow()` function creates a flow that uses Lakeflow pipelines change data capture (CDC) functionality to process source data from a change data feed (CDF).

Note

This function replaces the previous function `apply_changes()`. The two functions have the same signature. Databricks recommends updating to use the new name.

Important

You must declare a target streaming table to apply changes into. You can optionally specify the schema for your target table. When specifying the schema of the `create_auto_cdc_flow()` target table, you must include the `__START_AT` and `__END_AT` columns with the same data type as the `sequence_by` fields.

To create the required target table, you can use the [create\_streaming\_table()](<../ldp_python_ref_streaming_table.md>) function in the pipeline Python interface.

## Sections (read in order)

1. [Syntax](<01_Syntax.md>)
2. [Parameters](<02_Parameters.md>)
3. [Notes](<03_Notes.md>)
