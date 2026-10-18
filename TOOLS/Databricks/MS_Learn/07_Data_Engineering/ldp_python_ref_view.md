---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# temporary_view

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-view)

<!-- explainer:start -->
> **From Microsoft Learn** - Define a temporary view in Lakeflow pipelines with the `@temporary_view` Python decorator; results are calculated when the view is queried.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To define a view in a pipeline with Python, apply the `@temporary_view` decorator, then reference views by name in other queries, including materialized views and streaming tables. The results of the view are calculated when queried.

Note

The older `dlt` module used the `@view` decorator to define a temporary view. Databricks recommends using the `pyspark.pipelines` module (imported as `dp`) and the `@temporary_view` decorator to define temporary views.

## Syntax

```python
from pyspark import pipelines as dp

@dp.temporary_view(
  name="<name>",
  comment="<comment>")
@dp.expect(...)
def <function-name>():
    return (<query>)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| **function** | `function` | Required. A function that returns an Apache Spark DataFrame or streaming DataFrame from a user-defined query. |
| `name` | `str` | The view name. If not provided, defaults to the function name. The name must be unique within the catalog and schema targeted by the pipeline. |
| `comment` | `str` | A description for the table. |
