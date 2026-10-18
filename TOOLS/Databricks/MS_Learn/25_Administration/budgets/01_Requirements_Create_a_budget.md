---
id: "TOOLS/Databricks/MS_Learn/25_Administration/budgets/01_Requirements_Create_a_budget"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and monitor budgets - Requirements + Create a budget

[← overview](<_index.md>) · [What a Unity Gateway budget covers →](<02_What_a_Unity_Gateway_budget_covers.md>) · section 1/4 of [Create and monitor budgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to set up and monitor budgets in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- You must be an account admin to create and manage budgets.
- Workspace admins can create and manage budgets scoped to workspaces they administer using [Governance Hub](<../governance_hub.md>).

To let other users view or manage a budget, grant them a budget role. See [Manage budget permissions](<../budget_permissions.md>).

1. In the [account console](https://accounts.azuredatabricks.net) sidebar, click **Usage**.
2. Click the **Budgets** tab then click **Add budget**.
3. Enter a **Name** for your budget.
4. In the **Definitions** section you can limit the budget's tracked spending based on product, workspace, and custom tags. If you leave these fields blank, your budget will measure usage across your whole account.

   1. In the **Workspaces** drop-down, select the workspaces you would like to include in your budget. Leave the field empty to track your entire account's usage.
   2. In the **Resource types** drop-down, select **All** to track spend across every Azure Databricks product, or **Unity Gateway** to track only spend through Unity Gateway endpoints.
   3. (Optional) In the **Resource tags** section, you can scope the budget to a selection of custom tags. If you add tags to this section, the budget will only track usage that includes the specified custom tags. For Unity Gateway budgets, tags are matched against endpoint tags.

      Warning

      Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.
5. Create up to four shared thresholds, which monitor monthly spend against a specified threshold. For each threshold:

   1. Click the **Add threshold** button.
   2. Enter a dollar amount in the **Monthly threshold** field.
   3. Enter a comma-separated list of email addresses in the **Email addresses** field. These addresses receive alerts when spending exceeds the threshold. If you leave the field blank, no email notifications are sent for that threshold, but you can still track the budget in the account console.
   4. (Optional) Check **Block usage** to prevent users from making further requests through Unity Gateway when the threshold is reached.
   5. Click **Add**.
6. (Budgets for Unity Gateway only) Optionally configure a **Per-user spend threshold**. This threshold tracks individual Unity Gateway usage within the budget. When a per-user threshold is crossed, an alert is sent out and usage can optionally be blocked. This threshold applies to each user in the account.

   1. Enter a dollar amount in the **Monthly threshold** field. Each user gets their own copy of the threshold, which applies to their Unity Gateway requests that fall within the budget's scope.
   2. Enter a comma-separated list of email addresses in the **Email addresses** field. These addresses receive alerts when a user's spending exceeds the threshold. The notification identifies the user, their month-to-date spend, and the budget.
   3. (Optional) Check **Block usage** to prevent the user from making further requests through Unity Gateway when the threshold is reached.

      Important

      Budget email notifications include the budget name, user identity for per-user thresholds, and defined custom tags. Email recipients do not need to be Azure Databricks users. Ensure you are protecting sensitive data when naming the budget, selecting tags, and adding email recipients.
7. (Optional) Configure **Per-user overrides** to grant specific users or groups a higher spending limit than the default per-user threshold. Users covered by an override spend up to the override amount rather than the default per-user limit. If a user belongs to multiple override groups, the highest threshold applies.
8. Click **Create**.
