---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectations/04_Manage_multiple_expectations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data quality with pipeline expectations - Manage multiple expectations

[← Fail on invalid records](<03_Fail_on_invalid_records.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Manage data quality with pipeline expectations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Expectations in Lakeflow pipelines apply SQL constraints that validate data as it flows through a pipeline, and can warn, drop, or fail on invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

While both SQL and Python support multiple expectations in a single dataset, only Python allows you to group multiple expectations and specify collective actions.

![LFP with multiple expectations flow graph](<../../_media/multiple_expectations_flow_graph_d704ce_2f9035.png>)

You can group multiple expectations together and specify collective actions using the functions `expect_all`, `expect_all_or_drop`, and `expect_all_or_fail`.

These decorators accept a Python dictionary as an argument, where the key is the expectation name and the value is the expectation constraint. You can reuse the same set of expectations in multiple datasets in your pipeline. The following shows examples of each of the `expect_all` Python operators:

```python
valid_pages = {"valid_count": "count > 0", "valid_current_page": "current_page_id IS NOT NULL AND current_page_title IS NOT NULL"}

@dp.table
@dp.expect_all(valid_pages)
def raw_data():
  # Create a raw dataset

@dp.table
@dp.expect_all_or_drop(valid_pages)
def prepared_data():
  # Create a cleaned and prepared dataset

@dp.table
@dp.expect_all_or_fail(valid_pages)
def customer_facing_data():
  # Create cleaned and prepared to share the dataset
```
