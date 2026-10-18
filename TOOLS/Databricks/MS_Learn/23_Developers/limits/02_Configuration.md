---
id: "TOOLS/Databricks/MS_Learn/23_Developers/limits/02_Configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks Git folder limits and reference - Configuration

[← File and repo limits](<01_File_and_repo_limits.md>) · [Source management →](<03_Source_management.md>) · section 2/5 of [Azure Databricks Git folder limits and reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about size limits, supported features, security considerations, and CI/CD behavior for Databricks Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/limits](https://learn.microsoft.com/en-us/azure/databricks/repos/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Not all standard Git features work in Git folders, and content is stored differently than in a local clone. The following topics explain how storage works, which servers are supported, and how features like `.gitignore` and submodules behave.

### Repository content storage

Azure Databricks temporarily clones repository contents to disk in the control plane. The control plane database stores notebook files like those in the main workspace. Non-notebook files are stored on disk for up to 30 days.

### On-premises and self-hosted Git servers

Databricks Git folders support GitHub Enterprise, Bitbucket Server, Azure DevOps Server, and GitLab Self-managed if the server is internet-accessible. See [Git Proxy Server for Git folders](<../git_proxy/_index.md>) for on-premises integration.

To integrate with a Bitbucket Server, GitHub Enterprise Server, or GitLab self-managed instance that isn't internet-accessible, contact your Azure Databricks account team.

### Supported asset types

For details on supported asset types, see [Supported asset types in Git folders](<../supported_artifact_types.md>).

### .gitignore file support

Git folders support `.gitignore` files. To prevent Git from tracking a file, add the filename (including extension) to a `.gitignore` file. Either create one or use an existing file cloned from your remote repository.

`.gitignore` works only for untracked files. Adding an already-committed file to `.gitignore` doesn't remove it from Git history or reduce repository size. To remove committed files, see [Reduce repository size](#reduce-repo-size).

### Git submodule support

Standard Git folders don't support Git submodules, but Git folders with Git CLI access can use them. See [Use Git CLI commands](<../git_operations_with_repos/_index.md>).

### Azure Data Factory support

Azure Data Factory (ADF) supports Git folders.
