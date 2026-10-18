---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flow_examples/01_Example_Create_a_default_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use flows in Lakeflow pipelines - Example: Create a default flow

[← overview](<_index.md>) · [Example: Define a flow separately from its target →](<02_Example_Define_a_flow_separately_f.md>) · section 1/6 of [Use flows in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use flows in Lakeflow pipelines: create default and explicit flows, write to a streaming table from multiple sources, backfill data, and replace UNION queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a pipeline, you typically define a table or view along with the query that supports it. For example, this query creates a streaming table named `customers_silver` by reading from `customers_bronze`. The streaming table and its default flow are created together in a single step.

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE customers_silver
AS SELECT * FROM STREAM(customers_bronze)
```

### Python

```python
from pyspark import pipelines as dp

@dp.table()
def customers_silver():
  return spark.readStream.table("customers_bronze")
```

The default flow for a streaming table is an *append* flow that adds new rows with each update, and it has the same name as the target. This is the most common way to use pipelines: you create a flow and its target in a single step. You can use it to ingest or transform data. For more about flow concepts, see [Load and process data incrementally with Lakeflow pipeline flows](<../flows.md>).
