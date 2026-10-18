---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/testing/05_Run_unit_tests"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for Databricks notebooks - Run unit tests

[← Write unit tests](<04_Write_unit_tests.md>) · [Additional resources →](<06_Additional_resources.md>) · section 5/6 of [Unit testing for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Unit test code functions in Azure Databricks notebooks with pytest (Python), testthat (R), ScalaTest (Scala), and SQL UDFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to run the unit tests that you coded in the preceding section. When you run the unit tests, you get results showing which unit tests passed and failed.

If you added the unit tests from the preceding section to your Azure Databricks workspace, you can run these unit tests from your workspace. You can run these unit tests either [manually](<../run_notebook.md>) or [on a schedule](<../schedule_notebook_jobs.md>).

### Python

Create a Python notebook in the same folder as the preceding `test_myfunctions.py` file in your repo, and add the following contents.

In the new notebook's first cell, add the following code, and then run the cell, which calls the `%pip` magic. This magic installs `pytest`.

```python
%pip install pytest
```

In the second cell, add the following code and then run the cell. Results show which unit tests passed and failed.

```python
import pytest
import sys

# Skip writing pyc files on a readonly filesystem.
sys.dont_write_bytecode = True

# Run pytest.
retcode = pytest.main([".", "-v", "-p", "no:cacheprovider"])

# Fail the cell execution if there are any test failures.
assert retcode == 0, "The pytest invocation failed. See the log for details."
```

### R

Create an R notebook in the same folder as the preceding `test_myfunctions.r` file in your repo, and add the following contents.

In the first cell, add the following code, and then run the cell, which calls the `install.packages` function. This function installs `testthat`.

```r
install.packages("testthat")
```

In the second cell, add the following code, and then run the cell. Results show which unit tests passed and failed.

```r
library(testthat)
source("myfunctions.r")

test_dir(".", reporter = "tap")
```

### Scala

Run the first and then second cells in the notebook from the preceding section. Results show which unit tests passed and failed.

### SQL

Run each of the three cells in the notebook from the preceding section. Results show whether each unit test passed or failed.

If you no longer need the view after you run your unit tests, you can delete the view. To delete this view, you can add the following code to a new cell within one of the preceding notebooks and then run only that cell.

```sql
DROP VIEW view_diamonds;
```

Tip

You can view the results of your notebook runs (including unit test results) in your cluster's [driver logs](<../../18_Compute/clusters_manage/_index.md>). You can also specify a location for your cluster's [log delivery](<../../18_Compute/configure/_index.md>).

You can set up a continuous integration and continuous delivery or deployment (CI/CD) system, such as GitHub Actions, to automatically run your unit tests whenever your code changes. For an example, see the coverage of GitHub Actions in [Software engineering best practices for Databricks notebooks](<../best_practices/_index.md>).
