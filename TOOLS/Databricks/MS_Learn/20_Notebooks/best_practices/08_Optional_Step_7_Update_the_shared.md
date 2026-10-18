---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/08_Optional_Step_7_Update_the_shared"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - (Optional) Step 7: Update the shared code in GitHub to trigger tests

[← (Optional) Step 6: Set up the repo to test the code and run the notebook automatically whenever the code changes](<07_Optional_Step_6_Set_up_the_repo_to.md>) · [overview ↑](<_index.md>) · section 8/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you make a change to the shared code and then push the change into your GitHub repo, which immediately triggers the tests automatically, based on the GitHub Action from the previous step.

### Step 7.1: Create another working branch in the repo

1. From the **Workspace** browser, open the **best-notebooks** Git folder.
2. Next to the folder's name, click the **first\_tests** Git branch button.
3. In the **best-notebooks** dialog, click the drop-down arrow next to the **first\_tests** branch, and select **main**.
4. Click the **Pull** button. If prompted to proceed with pulling, click **Confirm**.
5. Click the **+** (**Create branch**) button.
6. Enter `trigger_tests`, and then click **Create**. (You can give your branch a different name.)
7. Close this dialog.

### Step 7.2: Change the shared code

1. From the **Workspace** browser, in the **best-notebooks** Git folder, click the **covid\_analysis/transforms.py** file.
2. Change the third line of this file:

   ```python
   # Filter by country code.
   ```

   To this:

   ```python
   # Filter by country code. If not specified, use "USA."
   ```

### Step 7.3: Check in the change to trigger the tests

1. Next to the file's name, click the **trigger\_tests** Git branch button.
2. In the **best-notebooks** dialog, on the **Changes** tab, make sure **covid\_analysis/transforms.py** is selected.
3. For **Commit message (required)**, enter `Updated comment`.
4. For **Description (optional)**, enter `This updates the comment for filter_country.`
5. Click **Commit & Push**.
6. Click the pull request link in **Create a pull request on your git provider** in the banner, and then create the pull request in GitHub.
7. On the pull request page, wait for the icon next to **Run pre-merge Databricks tests / unit-test-notebook (pull\_request)** to display a green check mark. (It may take a few moments for the icon to appear.) If there is a red X instead of a green check mark, click **Details** to find out why. If the icon or **Details** are no longer showing, click **Show all checks**.
8. If the green check mark appears, merge the pull request into the `main` branch.
