---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectations/03_Fail_on_invalid_records"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data quality with pipeline expectations - Fail on invalid records

[← Expectation tracking metrics](<02_Expectation_tracking_metrics.md>) · [Manage multiple expectations →](<04_Manage_multiple_expectations.md>) · section 3/5 of [Manage data quality with pipeline expectations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Expectations in Lakeflow pipelines apply SQL constraints that validate data as it flows through a pipeline, and can warn, drop, or fail on invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When invalid records are unacceptable, use the `expect_or_fail` operator to stop execution immediately when a record fails validation. If the operation is a table update, the system atomically rolls back the transaction:

### Python

```python
@dp.expect_or_fail("valid_count", "count > 0")
```

### SQL

```sql
CONSTRAINT valid_count EXPECT (count > 0) ON VIOLATION FAIL UPDATE
```

Important

In a triggered pipeline, the failure of a single flow does not cause other parallel flows to fail. In a continuous pipeline, an expectation failure stops the flow, all dependent flows, and the pipeline emits a message explaining why it stopped.

For more control over workflow orchestration when a validation fails, split the validation and downstream work into separate pipelines and coordinate them with control flow between the pipeline tasks. See [Validation tables and pipeline control flow](<../expectation_patterns/_index.md>).

![LFP flow failure explanation graph](<../../_media/flow_failure_explained_a87578_409d18.png>)

### Troubleshooting failed updates from expectations

When a pipeline fails because of an expectation violation, you must fix the pipeline code to handle the invalid data correctly before re-running the pipeline.

Expectations configured to fail pipelines modify the Spark query plan of your transformations to track information required to detect and report violations. You can use this information to identify which input record resulted in the violation for many queries. Lakeflow pipelines provide a dedicated error message to report such violations. Here's an example of an expectation violation error message:

```console
[EXPECTATION_VIOLATION.VERBOSITY_ALL] Flow 'sensor-pipeline' failed to meet the expectation. Violated expectations: 'temperature_in_valid_range'. Input data: '{"id":"TEMP_001","temperature":-500,"timestamp_ms":"1710498600"}'. Output record: '{"sensor_id":"TEMP_001","temperature":-500,"change_time":"2024-03-15 10:30:00"}'. Missing input data: false
```
