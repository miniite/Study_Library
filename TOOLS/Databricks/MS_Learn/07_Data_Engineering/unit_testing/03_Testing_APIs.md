---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unit_testing/03_Testing_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for pipelines - Testing APIs

[← Limitations](<02_Limitations.md>) · [Examples - Example 1: Testing aggregations with row count, schema, and null handling →](<04_Examples_Example_1_Testing_aggrega.md>) · section 3/8 of [Unit testing for pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Write and run Python unit tests for Lakeflow pipeline transformation logic using mock data to test Auto CDC, expectations, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing](https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| API | Description |
| --- | --- |
| `TestPipeline.active()` | Returns a `TestPipeline` object for the pipeline currently being edited in the Lakeflow Pipelines Editor. This object is a reference to the pipeline including its source code, configurations, default catalog/schema, etc. |
| `test_pipeline.run(test_spark, set([table_names]))` | Synchronously executes an update of the pipeline, performing a selective refresh if table names are specified. Returns after pipeline execution succeeds or terminates with an exception. Returns a `TestUpdateStatus` describing the run. |
| `status.is_success` | `True` if the update completed successfully. When an update fails, `status.error_message` and `status.error_class` describe the failure. |
| `status.event_log` | The event log for this run, as a DataFrame filtered to this run's update. Use it to assert on the events the update emitted, such as flow progress or data quality expectations. Can be `None` if no event log table is available. The `details` column is a raw JSON string, matching the `event_log` table-valued function, so parse it before asserting on nested fields. |
| `test_pipeline.event_log` | The event log for every run in the current test, as a DataFrame. Runs accumulate across each `run()` call in the test, so use this to assert across multiple runs and `status.event_log` to assert on a single run. Can be `None` if no event log table is available. |
| `status.flow_info` | A dictionary keyed by flow name, with one `FlowInfo` entry per non-view flow the run executed. Each `FlowInfo` reports what that flow did: `records_written` (total output rows), `duration` (wall-clock run time), and `recompute_type` (`"incremental"` or `"full_recompute"`). Any field is `None` when it could not be determined for that flow. Use it to assert on a flow's outcome without parsing the event log yourself. |
| `test_spark` fixture | Creates a test SparkSession with catalog-table redirection that automatically redirects table reads and writes that reference a table **by name** (for example, `spark.read.table("catalog.schema.table")` or `df.write.saveAsTable("catalog.schema.table")`) to a temporary test schema. Redirection applies only to name-based table operations; it does *not* cover reads or writes addressed by path or through a connector, which act directly on the real system. See [Limitations](#limitations). |

### Create mock data

You can mock input data using either SQL or `createDataFrame`:

```python
# Option 1: Using SQL
test_spark.sql("""
    CREATE TABLE catalog.schema.table_name AS
    SELECT * FROM VALUES
        (1, 'value1'),
        (2, 'value2')
    AS t(id, name)
""")

# Option 2: Using createDataFrame
df = test_spark.createDataFrame(
    [(1, 'value1'), (2, 'value2')],
    schema=["id", "name"]
)
df.write.saveAsTable("catalog.schema.table_name")
```

To generate larger volumes of realistic synthetic data, you can use the [Faker](https://faker.readthedocs.io/) library. Run `%pip install faker` in your pipeline first, then build a DataFrame from Faker-backed UDFs:

```python
# Option 3: Using Faker for synthetic data
from pyspark.sql import functions as F
from faker import Faker

fake = Faker()
fake_firstname = F.udf(fake.first_name)
fake_lastname = F.udf(fake.last_name)
fake_email = F.udf(fake.ascii_company_email)

df = (
    test_spark.range(0, 100)
    .withColumn("firstname", fake_firstname())
    .withColumn("lastname", fake_lastname())
    .withColumn("email", fake_email())
)
df.write.saveAsTable("catalog.schema.table_name")
```

### Run the pipeline or specific tables

```python
# Run specific tables
test_pipeline.run(test_spark, set(["catalog.schema.table1", "catalog.schema.table2"]))

# Run all tables in the pipeline
test_pipeline.run(test_spark)
```
