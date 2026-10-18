---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks

**Learn page, split into 8 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply software engineering best practices to your Azure Databricks notebooks: version control, code sharing, testing, and optionally continuous integration and continuous delivery or deployment (CI/CD).

In this walkthrough, you:

- Add notebooks to Azure Databricks Git folders for version control.
- Extract portions of code from one of the notebooks into a shareable module.
- Test the shared code.
- Run the notebooks from an Azure Databricks job.
- Optionally apply CI/CD to the shared code.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Set up Databricks Git folders](<02_Step_1_Set_up_Databricks_Git_folde.md>)
3. [Step 2: Import and run the notebook](<03_Step_2_Import_and_run_the_notebook.md>)
4. [Step 3: Move code into a shared module](<04_Step_3_Move_code_into_a_shared_mod.md>)
5. [Step 4: Test the shared code](<05_Step_4_Test_the_shared_code.md>)
6. [Step 5: Create a job to run the notebooks](<06_Step_5_Create_a_job_to_run_the_not.md>)
7. [(Optional) Step 6: Set up the repo to test the code and run the notebook automatically whenever the code changes](<07_Optional_Step_6_Set_up_the_repo_to.md>)
8. [(Optional) Step 7: Update the shared code in GitHub to trigger tests](<08_Optional_Step_7_Update_the_shared.md>)
