---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/10_Configure_sparse_checkout_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Configure sparse checkout mode

[← Reset a branch](<09_Reset_a_branch.md>) · [overview ↑](<_index.md>) · section 10/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sparse checkout is a client-side setting that allows you to clone and work with only a subset of the remote repository's directories in Azure Databricks. This is especially useful if your repository's size exceeds the Azure Databricks supported [limits](<../limits/_index.md>).

Enable sparse checkout mode when you clone a new repo. You can't disable sparse checkout mode after you enable it.

1. In the **Create Git folder** dialog, enable **Sparse checkout mode**.

   ![Sparse checkout option in the Add Git folder dialog.](<../../_media/sparse_checkout_option_de8c11_c75cda.png>)
2. In the **Cone patterns** box, specify the cone checkout patterns you want. Separate multiple patterns by line breaks.

### How cone patterns work

To understand how cone patterns work in sparse checkout mode, see the following diagram representing the remote repository structure.

![Remote repository structure without sparse checkout.](<../../_media/repo_structure_without_sparse_checkout_6_8a1be2.png>)

If you select **Sparse checkout mode**, but don't specify a cone pattern, the default cone pattern applies. This includes only the files in root and no subdirectories, resulting in a repo structure as follows:

![Sparse checkout: default cone pattern.](<../../_media/sparse_checkout_default_99c55c_6566a0.png>)

Setting the sparse checkout cone pattern as `parent/child/grandchild` recursively includes all contents of the `grandchild` directory. The files immediately in the `/parent`, `/parent/child` and root directory are also included. See the directory structure in the following diagram:

![Sparse checkout: Specify parent-grandchild-child folder cone pattern.](<../../_media/set_sparse_parent_grand_child_28812f_175a4c.png>)

Note

Exclusion behaviors (`!`) aren't supported in Git cone pattern syntax.

### Modify sparse checkout settings

After you create a repo, edit the sparse checkout cone pattern from **Settings** > **Advanced** > **Cone patterns**.

Note the following behavior:

- Removing a folder from the cone pattern removes it from Azure Databricks if there are no uncommitted changes.
- Adding a folder by editing the sparse checkout cone pattern adds it to Azure Databricks without requiring an additional pull.
- Sparse checkout patterns can't be changed to remove a folder when there are uncommitted changes in that folder.

  For example, if you edit a file in a folder and don't commit changes, then try to change the sparse checkout pattern to exclude that folder, the pattern is accepted but the folder isn't deleted. You need to revert the pattern to include that folder, commit your changes, and then reapply the new pattern.

### Make changes with sparse checkout

Edit existing files and commit and push them from the Git folder. When creating new folders of files, include them in the cone pattern you specified for that repo.

Including a new folder outside of the cone pattern results in an error during the commit and push operation. To fix it, edit the cone pattern to include the new folder you're trying to commit and push.

### Sparse checkout limitations

- Sparse checkout doesn't work for Azure DevOps repositories larger than 4 GB.
- You can't disable sparse checkout for a repo that was created with sparse checkout enabled.

## Manage Git folders programmatically

To manage Git folders using the API, see the [Repos API reference](https://docs.databricks.com/api/workspace/repos).

## Delete a Git folder

To remove a Git folder from your workspace:

1. Right-click the Git folder and select **Move to Trash**.
2. Click **Confirm and move to Trash**.

## Next steps

- Set up authentication to connect Azure Databricks to your Git provider. See [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>).
- Learn about size limits and other constraints for Git folders. See [Azure Databricks Git folder limits and reference](<../limits/_index.md>).
- Configure workspace-level settings for Git integration. See [Configure Git integration for Git folders](<../repos_setup/_index.md>).
