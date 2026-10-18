---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_apply_changes/03_Notes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# create_auto_cdc_flow - Notes

[← Parameters](<02_Parameters.md>) · [overview ↑](<_index.md>) · section 3/3 of [create_auto_cdc_flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Process change data capture (CDC) data from a change data feed in Lakeflow pipelines with the `create_auto_cdc_flow()` Python function.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For SCD Type 1 targets in triggered pipelines, one or more `create_auto_cdc_flow()` flows can share a target with one `AUTO CDC FROM SNAPSHOT` flow defined in Python or SQL. The following requirements apply:

- Give each `create_auto_cdc_flow()` a unique `name`.
- Use the same number of keys in the same order for all flows. Snapshot-flow key names are compared case-insensitively with `AUTO CDC` key names. Multiple `create_auto_cdc_flow()` flows must use identical key names and casing.
- Use exactly the same data type for `sequence_by` and the snapshot version.
- Do not define expectations on the `AUTO CDC FROM SNAPSHOT` flow.
- Set `ignore_null_updates` to `False`, and do not set `ignore_null_updates_column_list` or `ignore_null_updates_except_column_list`.
- If you add an `AUTO CDC` flow to an existing `AUTO CDC FROM SNAPSHOT` target, the target must not contain user columns whose names conflict with reserved `AUTO CDC` system columns.
- Do not use this pattern for SCD Type 2 or bitemporal targets.

For an example, see [Add a backfill to an AUTO CDC SCD Type 1 table](<../flows_backfill/_index.md>).
