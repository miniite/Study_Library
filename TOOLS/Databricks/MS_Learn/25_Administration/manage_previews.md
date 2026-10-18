---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_previews"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/manage-previews"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Azure Databricks previews

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/manage-previews)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage Databricks Previews in your organization's workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/manage-previews](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/manage-previews); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page tells you how to manage Azure Databricks previews in your account or workspace.

## Azure Databricks previews overview

Previews provide early access to Databricks features before they are released for General Availability (GA). They let organizations explore new capabilities, give feedback, and prepare for upcoming changes.

Previews can be enabled at two different scopes:

- Account-level previews apply to all workspaces in your account. Account admins manage these settings in the account console.
- Workspace-level previews apply only to a specific workspace. Workspace admins manage these settings in the workspace admin settings page.

Previews have different availability and default states depending on their release type. For a description of each release type, including who can use it, whether it's production-ready, and its default state, see [Platform releases](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types#platform-releases).

Important

**Private Preview and Beta restrictions and limitations**

- A product in either of these preview phases is not intended for use in production and is provided *AS-IS* consistent with your agreement with Databricks.
- Non-public information about the preview is confidential.
- We may change or discontinue the preview at any time without notice. We may also choose not to make the preview generally commercially available.
- These preview phases are not included in the SLA and do not have formal support. If you have questions or feedback, reach out to your Databricks contact.

## Manage account-level previews

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **Previews**.
3. Use toggles ![Toggle control in On position.](<../_media/toggle_on_2cd675_cc1dfd.png>) to enable or disable previews.

![The account Previews page helps you discover new features.](<../_media/account_previews_d591f6_9baa47.png>)

## Manage workspace-level previews

1. As a workspace admin, click your username in the top bar of the Databricks workspace.
2. From the menu, select **Previews**.

   ![Select the Previews menu item in the admin settings menu.](<../_media/preview_feature_setting_f739f6_a53720.png>)
3. Use toggles ![Toggle control in On position.](<../_media/toggle_on_2cd675_cc1dfd.png>) to enable or disable previews.

![The workspace Previews page helps you discover new features.](<../_media/workspace_previews_d3710d_e8313a.png>)
