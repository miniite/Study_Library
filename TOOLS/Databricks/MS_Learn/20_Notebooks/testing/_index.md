---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for Databricks notebooks

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing)

<!-- explainer:start -->
> **From Microsoft Learn** - Unit test code functions in Azure Databricks notebooks with pytest (Python), testthat (R), ScalaTest (Scala), and SQL UDFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can unit test functions in Databricks Python, R, Scala, and SQL notebooks with pytest, testthat, ScalaTest, and SQL user-defined functions (UDFs). *Unit testing* checks self-contained units of code, such as functions, early and often, so you find problems and mistaken assumptions in your notebook code sooner.

This page covers basic [unit testing](https://en.wikipedia.org/wiki/Unit_testing) with functions. Advanced concepts such as unit testing classes and interfaces, as well as the use of [stubs](https://en.wikipedia.org/wiki/Method_stub), [mocks](https://en.wikipedia.org/wiki/Mock_object), and [test harnesses](https://en.wikipedia.org/wiki/Test_harness), while also supported when unit testing for notebooks, are outside the scope of this page. This page also does not cover other kinds of testing methods, such as [integration testing](https://en.wikipedia.org/wiki/Integration_testing), [system testing](https://en.wikipedia.org/wiki/System_testing), [acceptance testing](https://en.wikipedia.org/wiki/Acceptance_testing), or [non-functional testing](https://en.wikipedia.org/wiki/Non-functional_testing) methods such as [performance testing](https://en.wikipedia.org/wiki/Software_performance_testing) or [usability testing](https://en.wikipedia.org/wiki/Usability_testing).

The following sections show:

- How to organize functions and their unit tests.
- How to write functions in Python, R, Scala, as well as user-defined functions in SQL, that are well-designed to be unit tested.
- How to call these functions from Python, R, Scala, and SQL notebooks.
- How to write unit tests in Python, R, and Scala by using the popular test frameworks [pytest](https://docs.pytest.org) for Python, [testthat](https://testthat.r-lib.org) for R, and [ScalaTest](https://www.scalatest.org) for Scala. Also how to write SQL that unit tests SQL user-defined functions (SQL UDFs).
- How to run these unit tests from Python, R, Scala, and SQL notebooks.

Note

Azure Databricks recommends writing and running your unit tests in a notebook. While you can run some commands in the web terminal, the web terminal has more limitations, such as a lack of support for Spark. See [Run shell commands in Azure Databricks web terminal](<../../18_Compute/web_terminal.md>).

## Sections (read in order)

1. [Organize functions and unit tests](<01_Organize_functions_and_unit_tests.md>)
2. [Write functions](<02_Write_functions.md>)
3. [Call functions](<03_Call_functions.md>)
4. [Write unit tests](<04_Write_unit_tests.md>)
5. [Run unit tests](<05_Run_unit_tests.md>)
6. [Additional resources](<06_Additional_resources.md>)
