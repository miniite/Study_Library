---
id: "TOOLS/Databricks/MS_Learn/23_Developers/limits/01_File_and_repo_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks Git folder limits and reference - File and repo limits

[← overview](<_index.md>) · [Configuration →](<02_Configuration.md>) · section 1/5 of [Azure Databricks Git folder limits and reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about size limits, supported features, security considerations, and CI/CD behavior for Databricks Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/limits](https://learn.microsoft.com/en-us/azure/databricks/repos/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks doesn't enforce a limit on repository size. However, the following limits apply:

- Working branches are limited to 1 GB.
- You can't view files larger than 10 MB in the Azure Databricks UI.
- Each Git operation supports up to 2 GB of memory and 4 GB of disk writes.
- Individual workspace files have separate size limits. See [Limitations](<../../06_Data_guides/workspace.md#limits>).

Databricks recommends keeping the total number of workspace assets and files under 20,000.

Because limits apply per operation, cloning a 5 GB repository fails, but cloning a 3 GB repository and later adding 2 GB succeeds. If your repository exceeds these limits, you might receive an error or a timeout during cloning, though the operation might still complete in the background.

To work with larger repositories, try [sparse checkout](<../git_operations_with_repos/_index.md>) or [Git CLI commands](<../git_operations_with_repos/_index.md>). To write temporary files that don't persist after cluster shutdown, use `$TEMPDIR`. This avoids exceeding branch size limits and offers better performance than writing to a working directory (CWD) in the workspace filesystem. See [Where should I write temporary files on Azure Databricks?](<../../06_Data_guides/write_data.md#write-temp-files>).

Local branches can remain in the associated Git folder for up to 30 days after the remote branch is deleted. To remove a local branch completely, delete the repository.

### Reduce repository size

If your repository exceeds size limits due to large files, adding them to `.gitignore` won't reduce repository size. Files already committed to Git remain in the repository history even when added to `.gitignore`.

To reduce repository size:

- Use Git tools like `git filter-repo` or BFG Repo-Cleaner to remove large files from commit history. This rewrites history and requires force-pushing to your remote repository.
- Clone only specific directories. See [Configure sparse checkout mode](<../git_operations_with_repos/_index.md>).
- Move unrelated code to separate repositories.

For more information, see [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) in the GitHub documentation.

### Monorepo support

Databricks recommends against creating Git folders backed by *monorepos*—large, single-organization Git repositories with thousands of files across many projects. Cloning a monorepo can exceed Git folder memory and disk limits and slow Git operations. If your repository contains multiple projects, consider splitting it or using sparse checkout to limit which directories are cloned. See [Configure sparse checkout mode](<../git_operations_with_repos/_index.md>).
