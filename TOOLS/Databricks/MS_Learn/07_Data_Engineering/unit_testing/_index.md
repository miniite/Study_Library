---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unit_testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for pipelines

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing)

<!-- explainer:start -->
> **From Microsoft Learn** - Write and run Python unit tests for Lakeflow pipeline transformation logic using mock data to test Auto CDC, expectations, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing](https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

For general information about Python unit testing in Databricks, see [Python unit testing](<../../06_Data_guides/python_unit_tests.md>).

Lakeflow pipelines support writing Python unit tests in the web-based Lakeflow Pipelines Editor. This enables you to validate Python or SQL transformation logic using mock data. With the pipeline testing framework, you can test edge cases, validate proprietary pipeline APIs (Auto CDC, streaming tables, expectations, append flows), and iterate using mock inputs for supported table-identifier operations. Review the isolation limitations before running tests.

- **Isolated test execution**: The framework provides a SparkSession that redirects table operations to a temporary test schema in the pipeline's default catalog, so you can mock input data and write test outputs without affecting production tables. Isolation applies to operations that reference a table by name; see [Limitations](#limitations).
- **Flexible test scope**: Execute a subset of a pipeline (individual tables, chains of dependent tables, or entire pipelines) on the pipeline's compute using the test SparkSession.
- **Result validation**: Verify the results of isolated output tables created in a test using standard pytest assertions.

## Sections (read in order)

1. [When to use unit testing + Requirements](<01_When_to_use_unit_testing_Requireme.md>)
2. [Limitations](<02_Limitations.md>)
3. [Testing APIs](<03_Testing_APIs.md>)
4. [Examples - Example 1: Testing aggregations with row count, schema, and null handling](<04_Examples_Example_1_Testing_aggrega.md>)
5. [Examples - Example 2: Testing Auto CDC](<05_Examples_Example_2_Testing_Auto_CD.md>)
6. [Examples - Example 3: Testing Auto CDC from snapshot](<06_Examples_Example_3_Testing_Auto_CD.md>)
7. [Examples - Example 4: Testing joins and expectations](<07_Examples_Example_4_Testing_joins_a.md>)
8. [Examples - Example 5: Asserting on a flow with `flow_info`](<08_Examples_Example_5_Asserting_on_a.md>)
