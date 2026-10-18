---
id: "TOOLS/Databricks/MS_Learn/23_Developers/manual_bundle/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a bundle manually - Requirements

[← overview](<_index.md>) · [Step 2: Add notebooks to the project →](<02_Step_2_Add_notebooks_to_the_projec.md>) · section 1/6 of [Create a bundle manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Create a bundle from scratch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks CLI version 0.218.0 or above. To check your installed version of the Databricks CLI, run the command `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Authentication configured for the Databricks CLI. U2M authentication is appropriate for trying out these steps in real time. See [Authentication for the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication).
- The remote Databricks workspace must have workspace files enabled. See [What are workspace files?](<../../06_Data_guides/workspace.md>).

## Step 1: Create the bundle

A bundle contains the artifacts you want to deploy and the settings for the resources you want to run.

1. Create or identify an empty directory on your development machine.
2. Switch to the empty directory in your terminal or open it in your IDE.

Tip

You can also use a directory containing a repository cloned from a Git provider. This enables you to manage your bundle with external version control and more easily collaborate with other developers and IT professionals on your project.

If you choose to clone a repo for this demo, Databricks recommends that the repo is empty or has only basic files in it such as `README` and `.gitignore`. Otherwise, any pre-existing files in the repo might be unnecessarily synchronized to your Azure Databricks workspace.
