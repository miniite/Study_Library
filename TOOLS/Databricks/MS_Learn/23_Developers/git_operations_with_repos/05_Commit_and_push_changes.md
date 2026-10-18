---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/05_Commit_and_push_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Commit and push changes

[← Switch to a different branch](<04_Switch_to_a_different_branch.md>) · [Author in a Git folder while acting as a role →](<06_Author_in_a_Git_folder_while_actin.md>) · section 5/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you add new notebooks or files, or make changes to existing notebooks or files, the Git folder UI highlights the changes.

![Git dialog with changes highlighted.](<../../_media/git_commit_push_42c5cb_1c9d63.png>)

Add a required commit message for the changes, and click **Commit & Push** to push the changes to the remote Git repository.

If you don't have permission to commit to the default branch, create a new branch and use your Git provider's interface to create a pull request and merge it into the default branch.

Note

Notebook outputs aren't included in commits by default when notebooks are saved in source file formats (`.py`, `.scala`, `.sql`, `.r`). For information on committing notebook outputs using the IPYNB format, see [Control IPYNB notebook output artifact commits](<../../20_Notebooks/notebook_format.md#notebook-outputs-commit>).
