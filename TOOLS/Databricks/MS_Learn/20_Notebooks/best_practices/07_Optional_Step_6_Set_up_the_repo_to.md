---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/07_Optional_Step_6_Set_up_the_repo_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - (Optional) Step 6: Set up the repo to test the code and run the notebook automatically whenever the code changes

[← Step 5: Create a job to run the notebooks](<06_Step_5_Create_a_job_to_run_the_not.md>) · [(Optional) Step 7: Update the shared code in GitHub to trigger tests →](<08_Optional_Step_7_Update_the_shared.md>) · section 7/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the previous step, you used a job to automatically test your shared code and run your notebooks at a point in time or on a recurring basis. However, you may prefer to trigger tests automatically when changes are merged into your GitHub repo, using a CI/CD tool such as [GitHub Actions](https://docs.github.com/actions).

### Step 6.1: Set up GitHub access to your workspace

In this substep, you set up a GitHub Actions workflow that runs jobs in the workspace whenever changes are merged into your repository. You do this by giving GitHub a unique Azure Databricks token for access.

For security reasons, Databricks discourages you from giving your Azure Databricks workspace user's personal access token to GitHub. Instead, Databricks recommends that you give GitHub a Microsoft Entra ID token that is associated with a Microsoft Entra ID service principal. For instructions, see the [Azure](https://github.com/marketplace/actions/run-databricks-notebook#azure) section of the [Run Databricks Notebook GitHub Action](https://github.com/marketplace/actions/run-databricks-notebook) page in the GitHub Actions Marketplace.

Important

Notebooks are run with all of the workspace permissions of the identity that is associated with the token, so Databricks recommends using a service principal. If you really want to give your Azure Databricks workspace user's personal access token to GitHub for personal exploration purposes only, and you understand that for security reasons Databricks discourages this practice, see the instructions to [create your workspace user's personal access token](<../../23_Developers/pat/_index.md>).

### Step 6.2: Add the GitHub Actions workflow

In this substep, you add a GitHub Actions workflow to run the `run_unit_tests` notebook whenever there is a pull request to the repo.

This substep stores the GitHub Actions workflow in a file that is stored within multiple folder levels in your GitHub repo. GitHub Actions requires a specific nested folder hierarchy to exist in your repo in order to work properly. To complete this step, you must use the website for your GitHub repo, because the Azure Databricks Git folder user interface does not support creating nested folder hierarchies.

1. In the website for your GitHub repo, click the **Code** tab.
2. Click the arrow next to **main** to expand the **Switch branches or tags** drop-down list.
3. In the **Find or create a branch** box, enter `adding_github_actions`.
4. Click **Create branch: adding\_github\_actions from 'main'**.
5. Click **Add file > Create new file**.
6. For **Name your file**, enter `.github/workflows/databricks_pull_request_tests.yml`.
7. In the editor window, enter the following code. This code uses the pull\_request hook from the [Run Databricks Notebook GitHub Action](https://github.com/marketplace/actions/run-databricks-notebook) to run the `run_unit_tests` notebook.

   In the following code, replace:

   - `<your-workspace-instance-URL>` with your Azure Databricks [instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>).
   - `<your-access-token>` with the token that you generated earlier.
   - `<your-cluster-id>` with your target [classic compute ID](<../../05_Workspace_UI/workspace_details.md#compute-resource-url-and-id>).

   ```yaml
   name: Run pre-merge Databricks tests

   on:
     pull_request:

   env:
     # Replace this value with your workspace instance name.
     DATABRICKS_HOST: https://<your-workspace-instance-name>

   jobs:
     unit-test-notebook:
       runs-on: ubuntu-latest
       timeout-minutes: 15

       steps:
         - name: Checkout repo
           uses: actions/checkout@v2
         - name: Run test notebook
           uses: databricks/run-notebook@main
           with:
             databricks-token: <your-access-token>

             local-notebook-path: notebooks/run_unit_tests.py

             existing-cluster-id: <your-cluster-id>

             git-commit: '${{ github.event.pull_request.head.sha }}'

             # Grant all users view permission on the notebook's results, so that they can
             # see the result of the notebook, if they have related access permissions.
             access-control-list-json: >
               [
                 {
                   "group_name": "users",
                   "permission_level": "CAN_VIEW"
                 }
               ]
             run-name: 'EDA transforms helper module unit tests'
   ```
8. Click **Commit changes**.
9. In the **Commit changes** dialog, enter `Create databricks_pull_request_tests.yml` into **Commit message**
10. Select **Commit directly to the adding\_github\_actions branch** and click **Commit changes**.
11. On the **Code** tab, click **Compare & pull request**, and then create the pull request.
12. On the pull request page, wait for the icon next to **Run pre-merge Databricks tests / unit-test-notebook (pull\_request)** to display a green check mark. (It may take a few moments for the icon to appear.) If there is a red X instead of a green check mark, click **Details** to find out why. If the icon or **Details** are no longer showing, click **Show all checks**.
13. If the green check mark appears, merge the pull request into the `main` branch.
