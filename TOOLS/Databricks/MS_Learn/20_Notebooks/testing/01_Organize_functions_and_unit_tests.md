---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/testing/01_Organize_functions_and_unit_tests"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for Databricks notebooks - Organize functions and unit tests

[← overview](<_index.md>) · [Write functions →](<02_Write_functions.md>) · section 1/6 of [Unit testing for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Unit test code functions in Azure Databricks notebooks with pytest (Python), testthat (R), ScalaTest (Scala), and SQL UDFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are a few common approaches for organizing your functions and their unit tests with notebooks. Each approach has its benefits and challenges.

For Python, R, and Scala notebooks, common approaches include the following:

- [Store functions and their unit tests outside of notebooks.](<../test_notebooks.md#separate-test-code-from-the-notebook>).
  - Benefits: You can call these functions with notebooks and outside of them. Test frameworks are better designed to run tests outside of notebooks. Azure Databricks provides a suite of tools to discover, run, and track Python unit tests directly in the workspace. See [Python unit testing in the workspace](<../../06_Data_guides/python_unit_tests.md>).
  - Challenges: This approach is not supported for Scala notebooks. This approach also increases the number of files to track and maintain.
- [Store functions in one notebook and their unit tests in a separate notebook.](<../test_notebooks.md#separate-test-code-from-the-notebook>).
  - Benefits: These functions are easier to reuse across notebooks.
  - Challenges: The number of notebooks to track and maintain increases. These functions cannot be used outside of notebooks. These functions can also be more difficult to test outside of notebooks.
- [Store functions and their unit tests within the same notebook.](<../test_notebooks.md>).
  - Benefits: Functions and their unit tests are stored within a single notebook for easier tracking and maintenance.
  - Challenges: These functions can be more difficult to reuse across notebooks. These functions cannot be used outside of notebooks. These functions can also be more difficult to test outside of notebooks.

For Python and R notebooks, Databricks recommends storing functions and their unit tests outside of notebooks. For Scala notebooks, Databricks recommends including functions in one notebook and their unit tests in a separate notebook.

For SQL notebooks, Databricks recommends that you store functions as SQL user-defined functions (SQL UDFs) in your schemas (also known as databases). You can then call these SQL UDFs and their unit tests from SQL notebooks.
