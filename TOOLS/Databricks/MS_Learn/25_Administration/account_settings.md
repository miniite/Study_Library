---
id: "TOOLS/Databricks/MS_Learn/25_Administration/account_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your Azure Databricks account

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage account-level Azure Databricks configurations, including user management, workspace creation, and diagnostic logging, and learn when to use the Azure Databricks account console or the Azure portal to manage your account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the settings available to account admins on the [account console](https://accounts.azuredatabricks.net).

Azure Databricks accounts are managed both through the Azure Databricks [account console](https://accounts.azuredatabricks.net) and the Azure Portal. In the account console, account admins manage [Unity Catalog metastores](<../27_Unity_Catalog/unity_catalog.md>), [users and groups](<users_groups/_index.md>), and various account-level settings including feature enablement, email preferences, language settings, and account naming.

The Azure Portal is where users with the Azure Contributor or Owner role can create workspaces, manage their subscriptions, and configure diagnostic logging. In Azure, the unique resource ID for the Azure Databricks service is `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d`.

To enable access to the account console, you must establish your account's first account admin following [Establish your first account admin](<admin_concepts/_index.md>).

## Switch between Azure Databricks accounts

If you belong to more than one account, you can switch between accounts in the Azure Databricks UI. To use the account switcher, click your account initial at the top-right corner of the Azure Databricks UI, then use **Switch account** to select the account you want to navigate to.

## Locate your account ID

To retrieve your account ID, go to the [account console](https://accounts.azuredatabricks.net) and click the down arrow next to your username in the upper right corner. In the drop-down menu, you can view and copy your **Account ID**.

You must be in the account console to retrieve the account ID. The ID will not display inside a workspace.

![Locate account ID](<../_media/account_id_92cc4a_06c4a2.png>)

## Add an account nickname

To help identify your Azure Databricks account in the Databricks UI, give your account a human-readable nickname. This nickname displays at the top of the account console and in the dropdown menu next to your account ID. Account nicknames are especially useful if you have more than one Azure Databricks account.

To add an account nickname:

1. Log in to the [account console](https://accounts.azuredatabricks.net) and click the **Settings** icon in the sidebar.
2. Click the **Account settings** tab.
3. Under **Account name**, enter your new account nickname, and then click **Save**.

You can update account nicknames at any time.

## Change the account console language settings

The account console is available in multiple languages. To change the account console language, click **Settings** > **Language Settings** > **My Preferences** tab.

## Manage email preferences

Azure Databricks can occasionally send emails with personalized product and feature recommendations based on your use of Azure Databricks. These messages may include information to help users get started with Azure Databricks or learn about new features and previews.

You can manage whether you receive these emails in the account console:

1. Log in to the [account console](https://accounts.azuredatabricks.net) and click the **Settings** icon in the sidebar.
2. In the **My preferences** section, click the **Instructional product and feature emails** toggle.

You can also manage your promotional email communications by clicking **Manage** under **Promotional email communications** or by going to the [Marketing preference center](https://preferences.databricks.com/). Non-admin users can update this setting by clicking the **My preferences** link next to their workspace in the account console.

## Enable notifications for Azure Databricks customer support messages

Messages from the Azure Databricks support team appear as service notifications in the customer's Azure Portal. Databricks recommends setting up alerts for service notifications so you can know when you receive a message. You set up alerts for service notifications in the Azure Service Health service in the Azure portal. See [Create activity log alerts on service notifications](https://learn.microsoft.com/en-us/azure/service-health/alerts-activity-log-service-notifications-portal).

## Move workspace between tenants (unsupported)

Currently, Azure Databricks **does not support** moving workspaces to a new tenant. If you move your workspaces to another tenant in Azure, the workspace will remain in the Azure Databricks account associated with the original tenant ID.
