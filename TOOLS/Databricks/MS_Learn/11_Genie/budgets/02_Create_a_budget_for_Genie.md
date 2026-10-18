---
id: "TOOLS/Databricks/MS_Learn/11_Genie/budgets/02_Create_a_budget_for_Genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage budgets and cost controls for Genie - Create a budget for Genie

[← How Genie billing works](<01_How_Genie_billing_works.md>) · [How shared and per-user thresholds work together →](<03_How_shared_and_per_user_thresholds.md>) · section 2/4 of [Manage budgets and cost controls for Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Set budgets in Unity Gateway to monitor and control spending on Genie usage across users, groups, and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/budgets](https://learn.microsoft.com/en-us/azure/databricks/genie/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Budgets are created and managed in the account console. See [Create and monitor budgets](<../../25_Administration/budgets/_index.md>) for more information.

To create a budget for Genie usage, use the **Unity Gateway** resource type and the `databricks-product: genie` resource tag. Don't add other resource tags to a Genie budget. Additional tags aren't supported and prevent the budget from tracking Genie usage.

Follow these steps to create a Genie budget with a shared threshold for a workspace, plus per-user thresholds and overrides:

1. In the [account console](https://accounts.azuredatabricks.net) sidebar, click **Usage**.
2. Click the **Budgets** tab. This tab shows existing budgets for the account.
3. Click **Create budget**.
4. In the **Scope** section, set the scope for the budget:

   1. Enter a **Name** for your budget.
   2. In the **Workspaces** drop-down, select the workspaces you would like to include in your budget. The budget is shared across all selected workspaces, tracking their combined usage against the same thresholds rather than applying a separate budget to each workspace. Select **All** to apply the budget to your entire account.
   3. In the **Resource types** drop-down, select **Unity Gateway**.
   4. In the **Resource tags** section:
      1. Click **Select tags**.
      2. In the **Key** drop-down, enter **databricks-product**.
      3. In the **Values** drop-down, enter **genie**.
5. Configure **Shared thresholds** to set a usage pool that applies to all users and workspaces in the budget scope.

   1. Click **![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) Add threshold**.
   2. Set an amount for the **Monthly threshold**. This is the monthly threshold shared among all users and workspaces defined in the budget scope.
   3. Under **When threshold exhausted**, check **Send alert** and/or **Block usage**. Checking **Block usage** blocks Genie usage for all users when the budget threshold is met. Databricks recommends checking only **Send alert**, then using per-user thresholds and overrides to block usage.
   4. If you checked **Send alert**, enter **Email addresses** to receive budget alerts when usage reaches the threshold.
   5. Click **Add**.
6. Configure **Per-user thresholds** to set the monthly threshold that applies to each user in the budget's scope.

   1. Click **![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) Add threshold**.
   2. Enter a dollar amount in the **Monthly threshold** field. This threshold applies to every user in the budget's scope, on top of their free monthly usage. For example, enter $100 to give every user a $100 monthly limit.
   3. Under **When threshold exhausted**, check **Send alert** and/or **Block usage**. Checking **Block usage** blocks Genie usage for the user when the budget threshold is met. You can set per-user overrides to grant certain users or groups a higher threshold.
   4. Enter a comma-separated list of email addresses in the **Email addresses** field. These addresses receive alerts when a user's spending exceeds the threshold. The notification identifies the user, their month-to-date spend, and the budget.

   Important

   Budget email notifications include the budget name, user identity for per-user thresholds, and defined custom tags. Email recipients do not need to be Azure Databricks users. Ensure you are protecting sensitive data when naming the budget, selecting tags, and adding email recipients.
7. Add per-user overrides to give some users or groups a higher threshold:

   1. Click **![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) Add override**.
   2. In the **Users** dropdown, select a specific user or a user group.
   3. Enter a dollar amount in the **Monthly threshold** field. This threshold overrides the default per-user threshold for the selected users, but it doesn't override the shared threshold. For example, give the `genie-code` group a $200 threshold so those users get a higher limit. If a user is in more than one user group, they inherit the most permissive threshold within the budget.
   4. Click **Add**.
8. Click **Create**.

![Example budget configuration for Genie usage.](<../../_media/genie_budget_94571b_004148.png>)

The image above shows an example budget configuration for Genie usage in the dais-development workspace, with a shared threshold of $5,000 and a per-user threshold of $100. Per-user overrides give users in the genie-code group a higher threshold of $200 and users in the power-users group $300 per month. If a user is in both genie-code and power-users, they inherit the more permissive threshold of $300.
