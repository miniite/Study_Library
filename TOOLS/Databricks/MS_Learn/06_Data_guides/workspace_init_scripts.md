---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workspace_init_scripts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/workspace-init-scripts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store init scripts in workspace files

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/workspace-init-scripts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to store and reference init scripts with workspace files in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/workspace-init-scripts](https://learn.microsoft.com/en-us/azure/databricks/files/workspace-init-scripts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends storing init scripts in workspace files in Databricks Runtime 11.3 LTS and above if you are not using Unity Catalog.

Note

There is limited support for init scripts in workspace files in Databricks Runtime 9.1 LTS and 10.4 LTS, but this support does not cover all common use patterns for init scripts, such as referencing other files from init scripts. Databricks recommends using init scripts in cloud object storage for Databricks Runtime 9.1 LTS and 10.4 LTS.

For more on workspace files, see [What are workspace files?](<workspace.md>).

## Where are init scripts stored in workspace files?

Init scripts can be stored in any location that user uploading the init script has permissions to. See [Folder ACLs](<../26_Security_compliance/access_control/_index.md>).

Like all workspace files, init scripts use access control lists (ACLs) to control permissions. By default, only the user uploading an init script and workspace admins have permissions on these files. See [File ACLs](<../26_Security_compliance/access_control/_index.md>).

Note

Some ACLs are inherited from directories to all files within a directory.

## Use init scripts stored in workspace files

Init scripts in workspace files are intended for use as cluster-scoped init scripts. See [Cluster-scoped init scripts](<../18_Compute/cluster_scoped.md>).
