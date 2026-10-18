---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/05_Step_4_Test_the_shared_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - Step 4: Test the shared code

[← Step 3: Move code into a shared module](<04_Step_3_Move_code_into_a_shared_mod.md>) · [Step 5: Create a job to run the notebooks →](<06_Step_5_Create_a_job_to_run_the_not.md>) · section 5/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you test the shared code from the last step. However, you want to test this code without running the `covid_eda_modular` notebook itself. This is because if the shared code fails to run, the notebook itself would likely fail to run as well. You want to catch failures in your shared code first before having your main notebook eventually fail later. This testing technique is a software engineering best practice.

Tip

For additional approaches to testing for notebooks, as well as testing for R and Scala notebooks, see [Unit testing for Databricks notebooks](<../testing/_index.md>).

### Step 4.1: Create another working branch in the repo

1. Next to the notebook's name, click the **first\_modules** Git branch button.
2. In the **best-notebooks** dialog, click the drop-down arrow next to the **first\_modules** branch, and select **main**.
3. Click the **Pull** button. If prompted to proceed with pulling, click **Confirm**.
4. Click **Create Branch**.
5. Enter `first_tests`, and then click **Create**. (You can give your branch a different name.)
6. Close this dialog.

### Step 4.2: Add the tests

In this substep, you use the [pytest](https://docs.pytest.org/) framework to test your shared code. In these tests, you [assert](https://docs.pytest.org/en/7.1.x/getting-started.html) whether particular test results are achieved. If any test produces an unexpected result, that particular test fails the assertion and thus the test itself fails.

1. From the **Workspace** browser, right-click your Git folder, and then click **Create > Folder**.
2. In the **New folder** dialog, enter `tests`, and then click **Create**.
3. From the **tests** folder, click **Create > File**.
4. In the **New File Name** dialog, enter `testdata.csv`, and then click **Create File**.
5. In **testdata.csv** editor window, enter the following test data:

   ```
   entity,iso_code,date,indicator,value
   United States,USA,2022-04-17,Daily ICU occupancy,
   United States,USA,2022-04-17,Daily ICU occupancy per million,4.1
   United States,USA,2022-04-17,Daily hospital occupancy,10000
   United States,USA,2022-04-17,Daily hospital occupancy per million,30.3
   United States,USA,2022-04-17,Weekly new hospital admissions,11000
   United States,USA,2022-04-17,Weekly new hospital admissions per million,32.8
   Algeria,DZA,2022-04-18,Daily ICU occupancy,1010
   Algeria,DZA,2022-04-18,Daily ICU occupancy per million,4.5
   Algeria,DZA,2022-04-18,Daily hospital occupancy,11000
   Algeria,DZA,2022-04-18,Daily hospital occupancy per million,30.9
   Algeria,DZA,2022-04-18,Weekly new hospital admissions,10000
   Algeria,DZA,2022-04-18,Weekly new hospital admissions per million,32.1
   ```
6. From the **tests** folder, click **Create > File**.
7. In the **New File Name** dialog, enter `transforms_test.py`, and then click **Create File**.
8. In **transforms\_test.py** editor window, enter the following test code. These tests use standard `pytest` [fixtures](https://docs.pytest.org/en/7.1.x/explanation/fixtures.html#about-fixtures) as well as a mocked in-memory pandas DataFrame:

   ```python
   # Test each of the transform functions.
   import pytest
   from textwrap import fill
   import os
   import pandas as pd
   import numpy as np
   from covid_analysis.transforms import *
   from pyspark.sql import SparkSession

   @pytest.fixture
   def raw_input_df() -> pd.DataFrame:
     """
     Create a basic version of the input dataset for testing, including NaNs.
     """
     return pd.read_csv('tests/testdata.csv')

   @pytest.fixture
   def colnames_df() -> pd.DataFrame:
     df = pd.DataFrame(
       data=[[0,1,2,3,4,5]],
       columns=[
         "Daily ICU occupancy",
         "Daily ICU occupancy per million",
         "Daily hospital occupancy",
         "Daily hospital occupancy per million",
         "Weekly new hospital admissions",
         "Weekly new hospital admissions per million"
       ]
     )
     return df

   # Make sure the filter works as expected.
   def test_filter(raw_input_df):
     filtered = filter_country(raw_input_df)
     assert filtered.iso_code.drop_duplicates()[0] == "USA"

   # The test data has NaNs for Daily ICU occupancy; this should get filled to 0.
   def test_pivot(raw_input_df):
     pivoted = pivot_and_clean(raw_input_df, 0)
     assert pivoted["Daily ICU occupancy"][0] == 0

   # Test column cleaning.
   def test_clean_cols(colnames_df):
     cleaned = clean_spark_cols(colnames_df)
     cols_w_spaces = cleaned.filter(regex=(" "))
     assert cols_w_spaces.empty == True

   # Test column creation from index.
   def test_index_to_col(raw_input_df):
     raw_input_df["col_from_index"] = raw_input_df.index
     assert (raw_input_df.index == raw_input_df.col_from_index).all()
   ```

Your repo structure should now look like this:

```text
├── covid_analysis
│  └── transforms.py
├── notebooks
│  ├── covid_eda_modular
│  └── covid_eda_raw (optional)
├── requirements.txt
└── tests
    ├── testdata.csv
    └── transforms_test.py
```

### Step 4.3: Run the tests

To speed up this walkthrough, in this substep you use an imported notebook to run the preceding tests. This notebook downloads and installs the tests' dependent Python packages into your workspace, runs the tests, and reports the tests' results. While you could run `pytest` from your cluster's [web terminal](<../../18_Compute/web_terminal.md>), running `pytest` from a notebook can be more convenient.

Note

Running `pytest` runs all files whose names follow the form `test_*.py` or `/*_test.py` in the current directory and its subdirectories.

1. From the **Workspace** browser, right-click the **notebooks** folder, and then click **Import**.
2. In the **Import Notebooks** dialog:

   1. For **Import from**, select **URL**.
   2. Enter the URL to the raw contents of the `run_unit_tests` notebook in the `databricks/notebook-best-practices` repo in GitHub. To get this URL:
      i. Go to <https://github.com/databricks/notebook-best-practices>.
      ii. Click the `notebooks` folder.
      iii. Click the `run_unit_tests.py` file.
      iv. Click **Raw**.
      v. Copy the full URL from your web browser's address bar over into the **Import Notebooks** dialog.

      Note

      The **Import Notebooks** dialog works with Git URLs for public repositories only.
   3. Click **Import**.
3. [Select the cluster to attach this notebook to](<../notebook_compute.md#attach>).
4. Click **Run All**.
5. Wait while the notebook runs.

After the notebook finishes running, in the notebook you should see information about the number of passing and failed tests, along with other related details. If the cluster was not already running when you started running this notebook, it could take several minutes for the cluster to start up before displaying the results.

Your repo structure should now look like this:

```text
├── covid_analysis
│  └── transforms.py
├── notebooks
│  ├── covid_eda_modular
│  ├── covid_eda_raw (optional)
│  └── run_unit_tests
├── requirements.txt
└── tests
    ├── testdata.csv
    └── transforms_test.py
```

### Step 4.4: Check in the notebook and related tests

1. Next to the notebook's name, click the **first\_tests** Git branch button.
2. In the **best-notebooks** dialog, on the **Changes** tab, make sure the following are selected:
   - **tests/transforms\_test.py**
   - **notebooks/run\_unit\_tests.py**
   - **tests/testdata.csv**
3. For **Commit message (required)**, enter `Added tests`.
4. For **Description (optional)**, enter `These are the unit tests for the shared code.`.
5. Click **Commit & Push**.
6. Click the pull request link in **Create a pull request on your git provider** in the banner.
7. In GitHub, create the pull request, and then merge the pull request into the `main` branch.
8. Back in your Azure Databricks workspace, close the **best-notebooks** dialog if it is still showing.
