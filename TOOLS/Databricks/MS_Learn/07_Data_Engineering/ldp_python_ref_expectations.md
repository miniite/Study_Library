---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_expectations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-expectations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expectations

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-expectations)

<!-- explainer:start -->
> **From Microsoft Learn** - Add data quality constraints to Lakeflow pipelines datasets with the `expect` family of Python decorators, which warn, drop, or fail on invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-expectations](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-expectations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Expectation decorators declare data quality constraints on materialized views, streaming tables, or temporary views created in a pipeline.

The `dp` module includes six decorators to control expectations behavior. The following table describes the dimensions on which these permutations differ:

| Behavior | Options |
| --- | --- |
| Action on violation | - Include the row in the target dataset. The count of valid and invalid records is logged alongside other dataset metrics. - Drop the row before writing to the target dataset. The count of dropped records is logged alongside other dataset metrics. - Immediately stop the update. This expectation causes a failure of a single flow and does not cause other flows in your pipeline to fail. |
| Number of expectations | A single expectation or multiple expectations. |

You can add multiple expectation decorators to your datasets, providing flexibility in strictness for your data quality constraints.

When you use `expect_all` decorators, each expectation has its own description and reports granular metrics.

## Syntax

Expectation decorators come after a `@dp.table()`, `@dp.materialized_view` or `@dp.temporary_view()` decorator and before a dataset definition function, as in the following example:

```python
from pyspark import pipelines as dp

@dp.table()
@dp.expect(description, constraint)
@dp.expect_or_drop(description, constraint)
@dp.expect_or_fail(description, constraint)
@dp.expect_all({description: constraint, ...})
@dp.expect_all_or_drop({description: constraint, ...})
@dp.expect_all_or_fail({description: constraint, ...})
def <function-name>():
    return (<query>)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `description` | `str` | Required. A description that identifies the constraint. Constraint descriptions must be unique for each dataset. |
| `constraint` | `str` | Required. The constraint clause is a SQL conditional statement that must evaluate to `true` or `false` for each record. The constraint contains the actual logic for what is being validated. When a record fails this condition, the expectation is triggered. |

The `expect_all` decorators require descriptions and constraints to be passed as a `dict` of key-value pairs.
