---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_apply_changes/01_Syntax"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# create_auto_cdc_flow - Syntax

[← overview](<_index.md>) · [Parameters →](<02_Parameters.md>) · section 1/3 of [create_auto_cdc_flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Process change data capture (CDC) data from a change data feed in Lakeflow pipelines with the `create_auto_cdc_flow()` Python function.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

```python
from pyspark import pipelines as dp

dp.create_auto_cdc_flow(
  target = "<target-table>",
  source = "<data-source>",
  keys = ["key1", "key2", "keyN"],
  sequence_by = "<sequence-column>",
  system_sequence_by = None, # optional
  ignore_null_updates = False, # optional
  ignore_null_updates_column_list = None, # optional
  ignore_null_updates_except_column_list = None, # optional
  columns_to_update = None, # optional
  apply_as_deletes = None, # optional
  apply_as_truncates = None, # optional
  column_list = None, # optional
  except_column_list = None, # optional
  stored_as_scd_type = "1", # optional
  track_history_column_list = None, # optional
  track_history_except_column_list = None, # optional
  name = None, # optional
  once = False # optional
)
```

For `create_auto_cdc_flow` processing, the default behavior for `INSERT` and `UPDATE` events is to *upsert* CDC events from the source: update any rows in the target table that match the specified key(s) or insert a new row when a matching record does not exist in the target table. Handling for `DELETE` events can be specified with the `apply_as_deletes` parameter.

To learn more about CDC processing with a change feed, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>). For an example of using the `create_auto_cdc_flow()` function, see [AUTO CDC examples](<../cdc/_index.md>).
