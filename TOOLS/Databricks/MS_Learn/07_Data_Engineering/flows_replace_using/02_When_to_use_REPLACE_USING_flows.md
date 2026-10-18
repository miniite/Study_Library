---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_using/02_When_to_use_REPLACE_USING_flows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partial snapshot replacement with REPLACE USING flows - When to use REPLACE USING flows

[← How REPLACE USING works](<01_How_REPLACE_USING_works.md>) · [Create a REPLACE USING flow →](<03_Create_a_REPLACE_USING_flow.md>) · section 2/4 of [Partial snapshot replacement with REPLACE USING flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use REPLACE USING flows in Lakeflow pipelines to replace all rows matching key columns from a stream of partial snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines offer three flows that overwrite existing rows. Choose based on what your source looks like and how it identifies the rows to replace:

- **Use REPLACE USING when** your source is a series of partial snapshots keyed by column. REPLACE USING overwrites only the data that has a match in the incoming data, leaving all other data untouched. It doesn't require a primary key.
- **Use AUTO CDC when** your source is a change data capture (CDC) feed with explicit **insert**, **update**, and **delete** operations, or you need **slowly changing dimension (SCD) Type 2** history. AUTO CDC also requires a true primary key. See [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).
- **Use REPLACE WHERE when** your source is a snapshot and you want to recompute and overwrite a range of the target table selected by a predicate, for example the last 7 days, as a batch operation. It doesn't require a primary key. See [Batch processing with REPLACE WHERE flows](<../flows_replace_where/_index.md>).
