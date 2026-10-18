---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flow_examples/02_Example_Define_a_flow_separately_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use flows in Lakeflow pipelines - Example: Define a flow separately from its target

[← Example: Create a default flow](<01_Example_Create_a_default_flow.md>) · [Example: Write to a streaming table from multiple Kafka topics →](<03_Example_Write_to_a_streaming_table.md>) · section 2/6 of [Use flows in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use flows in Lakeflow pipelines: create default and explicit flows, write to a streaming table from multiple sources, backfill data, and replace UNION queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can also create a flow for a table that you defined separately. The result is identical to creating a default flow, including using the same name for the streaming table and the flow:

### Python

```python
from pyspark import pipelines as dp

# create streaming table
dp.create_streaming_table("customers_silver")

# add a flow
@dp.append_flow(
  target = "customers_silver")
def customer_silver():
  return spark.readStream.table("customers_bronze")
```

### SQL

```sql
-- create a streaming table
CREATE OR REFRESH STREAMING TABLE customers_silver;

-- add a flow
CREATE FLOW customers_silver
AS INSERT INTO customers_silver BY NAME
SELECT * FROM STREAM(customers_bronze);
```

Defining a flow separately from its target lets you create multiple flows that append data to the same target. Use the `@dp.append_flow` decorator in the Python interface or the `CREATE FLOW...INSERT INTO` clause in the SQL interface to add flows for tasks such as the following:

- Add streaming sources that append data to an existing streaming table without requiring a full refresh. For example, you might have a table combining regional data from every region you operate in. As new regions are rolled out, you can add the new region data to the table without performing a full refresh. See [Example: Write to a streaming table from multiple Kafka topics](#multiple-sources).
- Update a streaming table by appending missing historical data (backfilling). You can use the `INSERT INTO ONCE` syntax to create a historical backfill that runs one time. See [Example: Run a one-time data backfill](#backfill) and [Backfilling historical data with pipelines](<../flows_backfill/_index.md>).
- Combine data from multiple sources and write to a single streaming table instead of using the `UNION` clause in a query. Using append flow processing instead of `UNION` allows you to update the target table incrementally without running a [full refresh update](<../updates/_index.md>). See [Example: Use append flow processing instead of `UNION`](#replace-union).

For Python queries, use the [create\_streaming\_table()](<../ldp_python_ref_streaming_table.md>) function to create a target table.

Important

- If you need to define data quality constraints with [expectations](<../expectations/_index.md>), define the expectations on the target table as part of the `create_streaming_table()` function or on an existing table definition. You cannot define expectations in the `@append_flow` definition.
- Flows are identified by a *flow name*, and this name is used to identify streaming checkpoints. The use of the flow name to identify the checkpoint means the following:
  - If an existing flow in a pipeline is renamed, the checkpoint does not carry over, and the renamed flow is effectively an entirely new flow.
  - You cannot reuse a flow name in a pipeline, because the existing checkpoint won't match the new flow definition.
