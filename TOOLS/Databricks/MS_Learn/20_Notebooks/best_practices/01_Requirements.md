---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - Requirements

[← overview](<_index.md>) · [Step 1: Set up Databricks Git folders →](<02_Step_1_Set_up_Databricks_Git_folde.md>) · section 1/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this walkthrough, you must provide the following resources:

- A remote repository with a [Git provider](<../../23_Developers/git_folders_concepts.md#supported-git-providers>) that Databricks supports. This article's walkthrough uses GitHub. This walkthrough assumes that you have a GitHub repository named `best-notebooks` available. (You can give your repository a different name. If you do, replace `best-notebooks` with your repo's name throughout this walkthrough.) [Create a GitHub repo](https://docs.github.com/get-started/quickstart/create-a-repo#create-a-repository) if you do not already have one.

  Note

  If you create a new repo, be sure to initialize the repository with at least one file, for example a `README` file.
- An Azure Databricks [workspace](<../../05_Workspace_UI/workspace.md>). [Create a workspace](https://learn.microsoft.com/en-us/azure/databricks/scenarios/quickstart-create-databricks-workspace-portal?tabs=azure-portal) if you do not already have one.
- An Azure Databricks [all-purpose cluster](<../../18_Compute/compute.md>) in the workspace. To run notebooks during the design phase, you [attach the notebooks to a running all-purpose cluster](<../notebook_compute.md#attach>). Later on, this walkthrough uses an Azure Databricks [job](<../../07_Data_Engineering/jobs.md>) to automate running the notebooks on this cluster. (You can also run jobs on [job clusters](<../../18_Compute/compute.md>) that exist only for the jobs' lifetimes.) [Create an all-purpose cluster](<../../18_Compute/configure/_index.md>) if you do not already have one.
