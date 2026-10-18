---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/03_Access_the_Git_dialog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Access the Git dialog

[← Use Git CLI commands](<02_Use_Git_CLI_commands.md>) · [Switch to a different branch →](<04_Switch_to_a_different_branch.md>) · section 3/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Access the Git dialog from a notebook or from the Azure Databricks Git folders browser.

- From a notebook, click the button next to the notebook name that identifies the current Git branch.

  ![Git dialog button on notebook.](<../../_media/toolbar_40a077_8e806a.png>)
- From the Azure Databricks Git folders browser, click **Git** beside the repo name.

A full-screen dialog appears where you can perform Git operations.

![The dialog used to perform Git operations in a Databricks workspace.](<../../_media/git_folder_ui1_8fbfaa_882310.png>)

1. Your current working branch. You can select other branches here. If other users have access to this Git folder, changing the branch also changes the branch for them if they share the same workspace. See a recommended [best practice](#best-practices) to avoid this problem.
2. Create a new branch.
3. File assets and subfolders checked into your current branch.
4. Show the current branch history.
5. Pull content from the remote Git repository.
6. Add a commit message and optional expanded description for your changes.
7. Commit your work to the working branch and push the updated branch to the remote Git repository.

Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to choose from additional Git branch operations, such as a hard reset, merge, or rebase.

![Menu in the Git folder dialog for branch operations.](<../../_media/git_folder_ui2_cf0502_c32c96.png>)

## Create a new branch

To create a new branch:

1. Open the [Git dialog](#open-the-git-dialog).
2. Click **Create Branch**.
3. Enter a name for the new branch and select the base branch.
4. Click **Create**.

![Git dialog new branch.](<../../_media/git_dialog_new_branch_796394_48249e.png>)
