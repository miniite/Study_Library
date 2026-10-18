---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/git_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/git-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Version control dashboards with Git

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/git-support)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Git folders to version control AI/BI dashboards, collaborate with team members, and streamline deployment across workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/git-support](https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/git-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to use Databricks Git folders for version control and collaborative dashboard development. It also describes how to implement CI/CD processes to develop and deploy dashboards across different workspaces.

## Overview

Databricks Git folders track dashboard changes and history, support team collaboration, and allow you to deploy dashboards to production and recover previous versions.

## Enable dashboard source control

Workspace admins can control workspace access from the [Previews page](<../25_Administration/manage_previews.md>). By default, the **Support Dashboards in Git folder** setting is **On**.

## Alternative: Manual version control

If you cannot enable Git folders, use the following manual workflow to track dashboard versions:

1. Export your dashboard as a JSON file. The file format is `lvdash.json`. See [Export, import, or replace a dashboard](<import_export.md>) for export instructions.
2. Add that file to a version control system, such as Git.
3. Edit the file. You can edit values in the text file directly or upload it back to your workspace and make changes in the UI.
4. Save the new file. If you've made changes in the UI, export your new file. Use your version control system to track dashboard changes and versions.
5. Update the existing dashboard. From the existing draft dashboard:
   1. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner and then click **Replace dashboard**.
   2. Click **Choose file** in the **Replace dashboard from file** dialog. Then, click **Overwrite**.

## How Git integration works with dashboards

Databricks Git folders track and manage changes to *draft* dashboards. The dashboard draft reflects all changes in a tracked dashboard. Git doesn't track publishing and scheduling configurations, such as warehouse selection and schedule creation. To manage these configurations, use the UI or automate changes with Declarative Automation Bundles or the AI/BI REST API.

- To use bundles for dashboard management, see [dashboard](<../23_Developers/resources/_index.md>).
- To publish and schedule dashboards with the REST API, see the [Lakeview](https://docs.databricks.com/api/workspace/lakeview) API reference.

Note

The Lakeview API uses the previous name for AI/BI dashboards.

Databricks Git folders manage common Git operations for dashboards and other workspace objects. To learn more, see [Azure Databricks Git folders](<../23_Developers/repos.md>).

## Applying source control to dashboards

To track dashboards with Git, place them in a Databricks Git folder. Use one of the following options:

- **New dashboards:** Create your dashboard within an existing Databricks Git folder to apply source control from the start.
- **Existing dashboards:** Move an existing dashboard into a Databricks Git folder to track it with Git.

## Managing permissions for source-controlled dashboards

Folder-level permissions apply to all objects within that folder, including dashboards. Dashboards in a Git folder inherit the parent folder's permissions in addition to any dashboard-specific permissions. Most Git operations require the CAN MANAGE permission. To learn more, see [Folder ACLs](<../26_Security_compliance/access_control/_index.md>) and [Git folder ACLs](<../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#git-folder-acls>).

## Recommended development workflow

Clone the repository into your own Databricks Git folder, use feature branches, and submit pull requests. The following table outlines how to use Git folders to manage dashboards during different phases of development and deployment.

Important

Switching Git branches is a destructive operation for dashboards. Azure Databricks removes dashboards that don't exist on the target branch. If you switch back, dashboards reappear with new URLs and IDs, which breaks published links, bookmarks, and API integrations. Verify the target branch before switching and update all references afterward.

| Project phase | Workflow | Expected outcome | Known limitations |
| --- | --- | --- | --- |
| Initial commit | - Move the dashboard into a Git folder in the workspace. - Commit and push to the remote Git repository. | Git tracks the dashboard in a remote repository. |  |
| Development | - Developers create Git folders on separate dev branches, typically in their home folders. - Commit changes to the development branch. - Merge development branches to main using pull requests. | - Developers work independently. - Git tracks dashboard versions. |  |
| Deployment | - Create a Git folder on the deployment branch in a non-user top-level folder. See [CI/CD with Databricks Git folders](<../23_Developers/ci_cd.md>). - Pull changes into the deployment folder. - Publish dashboards from this folder. - Remove edit+ access and restrict updates to Git. - Share dashboards with consumers. | - Consumers access a consistent, published version of the dashboard. - You can share dashboards in the same folder with different audiences. | Databricks doesn't provide built-in support for syncing a remote branch with a Git folder in the workspace, or deploying Declarative Automation Bundles with a dashboard resource from remote. Set up [CI/CD automation](<../23_Developers/ci_cd_c51792/_index.md>) to automate:   - Pulling updates from the remote repository. - Publishing dashboards after sync. - Deploying Declarative Automation Bundles after an update. |

For more best practices on collaboration in Databricks Git folders, see [Collaborate using Git folders](<../23_Developers/ci_cd.md#collaborate>).

## Limitations

Source control with AI/BI dashboards has the following limitations:

- Git-based jobs, such as jobs referencing Git URLs instead of workspace asset IDs or paths, don't work with dashboards.
