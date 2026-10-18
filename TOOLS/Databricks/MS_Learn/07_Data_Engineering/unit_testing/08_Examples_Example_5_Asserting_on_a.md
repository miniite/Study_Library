---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unit_testing/08_Examples_Example_5_Asserting_on_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for pipelines - Examples - Example 5: Asserting on a flow with `flow_info`

[← Examples - Example 4: Testing joins and expectations](<07_Examples_Example_4_Testing_joins_a.md>) · [overview ↑](<_index.md>) · section 8/8 of [Unit testing for pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Write and run Python unit tests for Lakeflow pipeline transformation logic using mock data to test Auto CDC, expectations, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing](https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Goal**: Verify how many rows a flow wrote, using the run's per-flow results rather than the output table.

`status.flow_info` reports what each flow did during the run, keyed by flow name. Each entry exposes `records_written`, `duration`, and `recompute_type`, so you can assert on a flow's outcome without parsing the event log. To assert on lower-level events, read the raw `status.event_log` DataFrame directly. See [Testing APIs](#testing-apis).

This example reuses the pipeline and `mock_properties` fixture from [Example 4](#example-4-testing-joins-and-expectations), where `@dp.expect_or_drop` filters out images uploaded before January 2024.

**Test**:

`records_written` counts the rows the flow wrote, so it reflects the expectation dropping a record.

```python
import pytest
from pyspark.pipelines.testing import TestPipeline, test_spark

test_pipeline = TestPipeline.active()

def test_flow_wrote_expected_row_count(test_spark):
    mock_properties(test_spark)
    # A fourth image uploaded before Jan 2024, which the expectation drops, plus a
    # matching amenities row so it survives the join and reaches the expectation.
    test_spark.sql("""
        INSERT INTO catalog.schema.property_images VALUES (104, 'img4.jpg', '2023-12-31')
    """)
    test_spark.sql("""
        INSERT INTO catalog.schema.property_amenities VALUES (104, 'gym')
    """)
    status = test_pipeline.run(test_spark, set(["catalog.schema.property_images_amenities_join"]))
    assert status.is_success
    # Four images are joined, but the expectation drops the one uploaded before Jan 2024,
    # so the flow reports three rows written.
    assert status.flow_info["property_images_amenities_join"].records_written == 3
```
