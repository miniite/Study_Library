---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_one/03_Account_level_Genie_One_data_handl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie One - Account-level Genie One data handling and processing

[← Interact with data assets](<02_Interact_with_data_assets.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Genie One is the simplified Azure Databricks UI for business users to view AI/BI dashboards, ask questions in natural language, and run Azure Databricks Apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/](https://learn.microsoft.com/en-us/azure/databricks/genie-one/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account-level Genie One is an account-wide discovery and search surface for dashboards, Genie Agents, Databricks Apps, and other assets that you have permission to access. When you open an asset, it opens in the originating workspace.

### System workspace for account-level Genie One

To support account-level features, Azure Databricks automatically provisions a managed workspace named `databricks-system-workspace` in your account. Account-level Genie One runs on this workspace.

The system workspace appears in the [`system.access.workspaces_latest`](<../../25_Administration/workspaces.md>) system table.

Like account-level Genie One, the system workspace does not aggregate or process data from [workspaces that use the compliance security profile](#compliance-profile-exclusion).

To remove the system workspace from your account, contact Azure Databricks support.

### Network connectivity

Account-level Genie One supports front-end Private Link (Beta). Users in your VPCs or on-premises networks can reach account-level Genie One over a private connection instead of the public internet. For setup, see [Configure inbound Private Link for account-level resources](<../../26_Security_compliance/front_end_private_connect_account.md>).

### What data is processed and where

When you use account-level Genie One, Databricks-generated metadata (such as asset identifiers, usage signals, and audit events) might be processed in the US. Customer data and metadata (such as tables, dashboards, charts, and similar objects) is stored in the same region as your workspace but processed according to your [Geo settings](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing):

- If you've disabled cross-Geo processing, processing happens in the same Geo as the workspace.
- If not, processing can happen across multiple Geos.

If your data residency or compliance policies do not permit metadata to be sent to US-based services, disable account-level Genie One using the control described in [Disable account-level Genie One](#enable). Disabling the feature stops account-level Genie One from sending additional metadata to US-based services.

### Workspaces using the compliance security profile are excluded

Account-level Genie One does not aggregate data from workspaces with the compliance security profile enabled.

### Disable account-level Genie One

Account admins can disable account-level Genie One in the account console. This setting applies to all users in the account and does not apply to workspace-level Genie One.

1. In the [account console](https://accounts.azuredatabricks.net), click ![User Settings Icon](<../../_media/user_settings_icon_5810a7_0f23ce.png>) **Settings**.
2. Click the **Feature enablement** tab.
3. Use the toggle ![Toggle control in On position.](<../../_media/toggle_on_2cd675_cc1dfd.png>) to disable **Genie**.

## Additional resources

- [Tutorial: Explore dashboards and query data in Genie One](<../../04_Get_started_tutorials/analyst_get_started.md>)
- [Chat in Genie One](<../chat/_index.md>)
- [AI/BI dashboards](<../../16_Business_intelligence/dashboards.md>)
- [Manage user entitlements](<../../26_Security_compliance/entitlements.md>)
