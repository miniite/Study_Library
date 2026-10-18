---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/09_Custom_bundle_templates_Share_a_cu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Custom bundle templates - Share a custom template

[← Custom bundle templates - Test the bundle template](<08_Custom_bundle_templates_Test_the_b.md>) · [Next steps →](<10_Next_steps.md>) · section 9/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want to share a bundle template with other users, you can store it in version control with any provider that Git supports and that your users have access to. To run the `bundle init` command with a Git URL, make sure that the `databricks_template_schema.json` file is in the root location relative to that Git URL.

Tip

You can put the `databricks_template_schema.json` file in a different folder, relative to the bundle's root. You can then use the `bundle init` command's `--template-dir` option to reference that folder, which contains the `databricks_template_schema.json` file.

#### Configure a custom template folder in the workspace

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Custom bundle templates can be made available for creating bundles in the workspace.

1. Store your bundle template in a GitHub repository and configure a Git folder to connect to it. For information about configuring a Git folder, see [Clone a repo](<../git_operations_with_repos/01_Clone_a_repo.md#clone-a-repo>).
2. As an account or workspace admin, navigate to **Settings** in the workspace. See [Manage your workspace](<../../25_Administration/workspace_settings.md>).
3. Click **Development**.
4. Under **Declarative Automation Bundles**, select a folder for custom templates. All custom bundle templates must be available at the root level of the folder. For example:

   ```
   folder-for-custom-templates/
   ├── example-custom-template
   ├── custom-template-2
   ├── custom-template-3
   ├── ...
   ```

   ![Select a custom bundle template folder](<../../_media/template_folder_e3459b_52538b.png>)
5. When the permissions dialog appears, give all users CAN VIEW access to the folder for custom templates or select **Don't give access** to set more granular permissions.

   1. To set more granular permissions, select the three dots within any folder and click **View details**.

      ![Set granular Git folder permissions](<../../_media/template_folder_details_0a9964_44111b.png>)
   2. Click **Share** in the **Git folder details** panel.
   3. Choose who can edit templates (CAN MANAGE) and who can create bundles using templates (CAN VIEW).

   For more information about permissions, see [Folder ACLs](<../../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#folder-acls>) and [Git folder ACLs](<../../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#git-folder-acls>).

Templates in this folder are now available for users when they create bundles in the workspace. See [Create a bundle](<../workspace_author/_index.md>).
