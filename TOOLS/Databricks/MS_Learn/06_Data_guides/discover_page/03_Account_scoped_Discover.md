---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/discover_page/03_Account_scoped_Discover"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/discover-page"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover page - Account-scoped Discover

[← Steps for consumers](<02_Steps_for_consumers.md>) · [Next steps →](<04_Next_steps.md>) · section 3/4 of [Discover page](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use the **Discover** page to browse curated data assets organized by domains and subdomains, and discover tables, dashboards, and Genie Agents in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/discover-page](https://learn.microsoft.com/en-us/azure/databricks/discover/discover-page); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to account-scoped Discover from the **Account settings** tab of the account console **Settings** page. It's on by default. When it's turned off, the **Scope** dropdown doesn't appear, and Discover shows only assets in the current workspace. Changes apply to new sessions.

By default, the **Discover** page shows the assets in your current workspace. With account-scoped Discover, you can browse and search assets across all of the workspaces and metastores in your account, without switching workspaces. This helps you find relevant data in workspaces you don't usually work in. Account-scoped Discover has some limitations. See [Limitations](#limitations).

Important

For accounts with many workspaces, account-scoped results can take longer to load.

### Switch between workspace and account scope

On the **Discover** page, use the **Scope** dropdown to switch between the current workspace and all workspaces in your account:

- **Current workspace**: Discover shows only the assets in the workspace you're signed in to.
- **All workspaces**: Discover shows assets from every workspace and metastore in your account that you have permission to access, including in search results.

![The Scope dropdown on the Discover page, showing the Current workspace and All workspaces options](<../../_media/discover_scope_toggle_20dbba_c977df.png>)

### What you can see

Account-scoped Discover respects your existing permissions, so you see only the assets you're authorized to discover and access across your account. Switching to account scope doesn't change your existing access permissions.

### Open an asset from another workspace

Each result shows the workspace or metastore that the asset belongs to. When you click an asset:

- If the asset is accessible from your current workspace, it opens in the current workspace, in the same browser tab.
- If the asset is in another workspace, it opens in that workspace in a new browser tab. You might need to sign in to the target workspace.
- If the asset is accessible from multiple other workspaces, you're prompted to select a workspace, and the asset opens in that workspace in a new browser tab.

## Provide feedback

1. In the Azure Databricks workspace, click your user icon, then click **Send feedback**.
2. Describe your feedback or issue in detail.
3. Submit your feedback directly to the Azure Databricks product team.

## Limitations

Account-scoped Discover has the following limitations:

- Curating domains and custom sections with assets from other workspaces isn't available. To add assets from other workspaces to a domain, or to create custom sections with those assets, you must do so from those workspaces. See [Domains and subdomains](<../../27_Unity_Catalog/domains/_index.md>).
- Asset names and file paths aren't replicated across regions, so you can't find assets in another region by searching for their name or file path.
