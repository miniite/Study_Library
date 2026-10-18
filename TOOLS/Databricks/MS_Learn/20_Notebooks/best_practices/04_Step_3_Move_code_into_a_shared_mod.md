---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/04_Step_3_Move_code_into_a_shared_mod"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - Step 3: Move code into a shared module

[← Step 2: Import and run the notebook](<03_Step_2_Import_and_run_the_notebook.md>) · [Step 4: Test the shared code →](<05_Step_4_Test_the_shared_code.md>) · section 4/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you move some of the code in your notebook into a set of shared functions outside of your notebook. This enables you to use these functions with other similar notebooks, which can speed up future coding and help ensure more predictable and consistent notebook results. Sharing this code also enables you to more easily test these functions, which as a software engineering best practice can raise the overall quality of your code as you go.

### Step 3.1: Create another working branch in the repo

1. Next to the notebook's name, click the **eda** Git branch button.
2. In the **best-notebooks** dialog, click the drop-down arrow next to the **eda** branch, and select **main**.
3. Click the **Pull** button. If prompted to proceed with pulling, click **Confirm**.
4. Click the **Create Branch** button.
5. Enter `first_modules`, and then click **Create**. (You can give your branch a different name.)
6. Close this dialog.

### Step 3.2: Import the notebook into the repo

To speed up this walkthrough, in this substep you import another existing notebook into your repo. This notebook does the same things as the previous notebook, except this notebook will call shared code functions that are stored outside of the notebook. Again, you could create your own notebook in your repo here and do the actual code sharing yourself.

1. From the **Workspace** browser, right-click the **notebooks** folder, and then click **Import**.
2. In the **Import** dialog:
   1. For **Import from**, select **URL**.
   2. Enter the URL to the raw contents of the `covid_eda_modular` notebook in the `databricks/notebook-best-practices` repo in GitHub. To get this URL:
      i. Go to <https://github.com/databricks/notebook-best-practices>.
      ii. Click the `notebooks` folder.
      iii. Click the `covid_eda_modular.py` file.
      iv. Click **Raw**.
      v. Copy the full URL from your web browser's address bar over into the **Import Notebooks** dialog.

      Note

      The **Import Notebooks** dialog works with Git URLs for public repositories only.
   3. Click **Import**.

### Step 3.3: Add the notebook's supporting shared code functions

1. From the **Workspace** browser, right-click the **best-notebooks** Git folder, and then click **Create > Folder**.
2. In the **New folder** dialog, enter `covid_analysis`, and then click **Create**.
3. From the **covid\_analysis** folder click **Create > File**.
4. In the **New File Name** dialog, enter `transforms.py`, and then click **Create File**.
5. In the **transforms.py** editor window, enter the following code:

   ```python
   import pandas as pd

   # Filter by country code.
   def filter_country(pdf, country="USA"):
     pdf = pdf[pdf.iso_code == country]
     return pdf

   # Pivot by indicator, and fill missing values.
   def pivot_and_clean(pdf, fillna):
     pdf["value"] = pd.to_numeric(pdf["value"])
     pdf = pdf.fillna(fillna).pivot_table(
       values="value", columns="indicator", index="date"
     )
     return pdf

   # Create column names that are compatible with Delta tables.
   def clean_spark_cols(pdf):
     pdf.columns = pdf.columns.str.replace(" ", "_")
     return pdf

   # Convert index to column (works with pandas API on Spark, too).
   def index_to_col(df, colname):
     df[colname] = df.index
     return df
   ```

Tip

For other code sharing techniques, see [Share code between Databricks notebooks](<../share_code.md>).

### Step 3.4: Add the shared code's dependencies

The preceding code has several Python package dependencies to enable the code to run properly. In this substep, you declare these package dependencies. Declaring dependencies improves reproducibility by using precisely defined versions of libraries.

1. From the **Workspace** browser, right-click the **best-notebooks** Git folder, and then click **Create > File**.

   Note

   You want the file that lists package dependencies to go into the Git folder's root, not into the **notebooks** or **covid\_analysis** folders.
2. In the **New File Name** dialog, enter `requirements.txt`, and then click **Create File**.
3. In the **requirements.txt** editor window, enter the following code:

   Note

   If the `requirements.txt` file is not visible, you may need to refresh your web browser.

   ```text
   -i https://pypi.org/simple
   attrs==21.4.0
   cycler==0.11.0
   fonttools==4.33.3
   iniconfig==1.1.1
   kiwisolver==1.4.2
   matplotlib==3.5.1
   numpy==1.22.3
   packaging==21.3
   pandas==1.4.2
   pillow==9.1.0
   pluggy==1.0.0
   py==1.11.0
   py4j==0.10.9.3
   pyarrow==7.0.0
   pyparsing==3.0.8
   pyspark==3.2.1
   pytest==7.1.2
   python-dateutil==2.8.2
   pytz==2022.1
   six==1.16.0
   tomli==2.0.1
   wget==3.2
   ```

   Note

   The preceding file lists specific package versions. For better compatibility, you can cross-reference these versions with the ones that are installed on your all-purpose cluster. See the “System environment” section for your cluster's Databricks Runtime version in [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

Your repo structure should now look like this:

```text
|-- covid_analysis
│  └── transforms.py
├── notebooks
│  ├── covid_eda_modular
│  └── covid_eda_raw (optional)
└── requirements.txt
```

### Step 3.5: Run the refactored notebook

In this substep, you run the `covid_eda_modular` notebook, which calls the shared code in `covid_analysis/transforms.py`.

1. From the **Workspace** browser, click the **covid\_eda\_modular** notebook inside the **notebooks** folder.
2. [Select the cluster to attach this notebook to](<../notebook_compute.md#attach>).
3. Click **Run All**.
4. Wait while the notebook runs.

After the notebook finishes running, in the notebook you should see similar results as the `covid_eda_raw` notebook: a plot of the data as well as over 600 rows of raw data in the Delta table. The main difference with this notebook is that a different filter is used (an `iso_code` of `DZA` instead of `USA`). If the cluster was not already running when you started running this notebook, it could take several minutes for the cluster to start up before displaying the results.

### Step 3.6: Check in the notebook and its related code

1. Next to the notebook's name, click the **first\_modules** Git branch button.
2. In the **best-notebooks** dialog, on the **Changes** tab, make sure the following are selected:
   - **requirements.txt**
   - **covid\_analysis/transforms.py**
   - **notebooks/covid\_eda\_modular.py**
3. For **Commit message (required)**, enter `Added refactored notebook`.
4. For **Description (optional)**, enter `This is the second version of the notebook.`
5. Click **Commit & Push**.
6. Click the pull request link in **Create a pull request on your git provider** in the banner.
7. In GitHub, create the pull request, and then merge the pull request into the `main` branch.
8. Back in your Azure Databricks workspace, close the **best-notebooks** dialog if it is still showing.
