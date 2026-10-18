---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_replace_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-replace-flow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# replace_flow

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-replace-flow)

<!-- explainer:start -->
> **From Microsoft Learn** - Add a REPLACE USING flow to a streaming table in Lakeflow pipelines with the `@dp.replace_flow` Python decorator, which returns a streaming DataFrame.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-replace-flow](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-replace-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The `@dp.replace_flow` decorator creates a REPLACE USING flow for a streaming table in your pipeline. On each update, the flow replaces all rows in the target table that match the `replace_using` key columns and leaves all other rows untouched. The function must return an Apache Spark streaming DataFrame. See [Partial snapshot replacement with REPLACE USING flows](<flows_replace_using/_index.md>).

Use `@dp.replace_flow` when your source is a series of partial snapshots keyed by column. To define the target table and the flow in a single statement instead, pass `replace_using` and `sequence_by` to [@dp.table](<ldp_python_ref_table.md>).

## Syntax

```python
from pyspark import pipelines as dp

dp.create_streaming_table("<target-table-name>") # Required only if the target table doesn't exist.

@dp.replace_flow(
  target = "<target-table-name>",
  replace_using = ["<key-column>", "<key-column>"],
  sequence_by = "<sequence-column>",
  name = "<flow-name>", # optional, defaults to function name
  comment = "<comment>", # optional
  spark_conf = {"<key>" : "<value>", "<key>" : "<value>"}) # optional
def <function-name>():
  return (<streaming-query>)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| function | `function` | Required. A function that returns an Apache Spark streaming DataFrame from a user-defined query. |
| `target` | `str` | Required. The name of the streaming table that is the target of the flow. |
| `replace_using` | `list` | Required. The key columns that identify which target rows to replace. Specify at least one column. Key columns can't be repeated, and each key column's type must be sortable. |
| `sequence_by` | `str` or `Column` | Required. The column that orders the updates. For each key, the highest sequence wins, and a lower-sequence row never overwrites a higher one already in the target. |
| `name` | `str` | The flow name. If not provided, defaults to the function name. |
| `comment` | `str` | A description for the flow. |
| `spark_conf` | `dict` | A list of Spark configurations for the execution of this query. |

## Examples

```python
from pyspark import pipelines as dp

# Keep the latest row for each order from a stream of partial snapshots
dp.create_streaming_table("orders_current")

@dp.replace_flow(
  target = "orders_current",
  replace_using = ["order_id"],
  sequence_by = "updated_at"
)
def orders_flow():
  return spark.readStream.table("order_updates")
```

Use more than one key column when a record is identified by a combination of columns:

```python
from pyspark import pipelines as dp

dp.create_streaming_table("accounts_current")

@dp.replace_flow(
  target = "accounts_current",
  replace_using = ["region", "account_id"],
  sequence_by = "updated_at"
)
def accounts_flow():
  return spark.readStream.table("account_updates")
```

## Limitations

- A streaming table supports a single `REPLACE USING` flow, and can't combine `REPLACE USING` with another flow type such as an append flow, an auto CDC flow, or a `REPLACE WHERE` flow.
- The query must be a streaming query. `@dp.replace_flow` rejects a non-streaming source.
- `REPLACE USING` flows require Databricks Runtime 18.2 and above.
