---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/git/01_Git_repository_source_vs_Git_folde"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/git"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Git with Lakeflow Jobs - Git repository source vs. Git folders + Configure a Git provider for a job

[← overview](<_index.md>) · [Sparse checkout for large repositories →](<02_Sparse_checkout_for_large_reposito.md>) · section 1/2 of [Use Git with Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Configure Git-backed Lakeflow Jobs tasks: check out source from a remote repository, use sparse checkout for large repos, and optimize checkout caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/git](https://learn.microsoft.com/en-us/azure/databricks/jobs/git); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Git repository source vs. Git folders

This page discusses tasks that can pull source code directly from a remote Git repository. Workspaces also support a feature called [Git folders](<../../23_Developers/repos.md>), where a folder in your workspace is synced with a Git repository. A task can use a Git folder as its source. However, you must manage syncing with the repository. Using a remote Git repository as described here automatically pulls new source, if available, at job run time.

Azure Databricks recommends referencing workspace paths in Git folders only for rapid iteration and testing during development. For staging and production jobs, configure tasks to reference a remote Git repository instead.

The jobs UI has a dialog to configure a remote Git repository. This dialog is accessible from the **Job details** pane under the **Git** heading, or in any task configured to use a **Git provider**. To access the dialog, click **Add Git settings** in the **Job details** pane.

In the **Git** dialog (labeled **Git information** if accessed during task configuration), enter the following details:

- The **Git repository URL**.
- Select your **Git provider** from the drop-down list.
- In the **Git reference** field, enter the identifier for a branch, tag, or commit that corresponds to the version of the source code you want to run.
- Select **branch**, **tag**, or **commit** from the drop-down.

You must specify only one of the following:

- **branch**: The name of the branch, for example, `main`.
- **tag**: The tag's name, for example, `release-1.0.0`.
- **commit**: The hash of a specific commit, for example, `e0056d01`.

Note

The dialog might prompt you with the following: **Git credentials for this account are missing. Add credentials**. You must configure a remote Git repository before using it as a reference. See [Configure Git integration for Git folders](<../../23_Developers/repos_setup/_index.md>).

When you view the run history of a task that runs code stored in a remote Git repository, the **Task run details** pane includes Git details, including the commit SHA associated with the run. See [View task run history](<../monitor/_index.md>).

## Run a Git job as a role

If your workspace uses [RBAC](<../../26_Security_compliance/rbac.md>), you can set a job's **Run as** identity to a group (role). The job then clones its Git repository using the [role's Git credential](<../../23_Developers/repos_setup/_index.md>), so a manager must configure that credential first, or the job fails to clone. To set a job's **Run as** to a group, see [Set Run as to a group](<../privileges_e21d18/_index.md>).

To fix a job that fails on a code issue, use one of the [authoring approaches](<../../23_Developers/git_operations_with_repos/_index.md>) on the job's repository and branch. Assume the role to reproduce and fix the issue against the role's data, commit the fix, then re-run the job.
