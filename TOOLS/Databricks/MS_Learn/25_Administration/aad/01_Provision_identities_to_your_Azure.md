---
id: "TOOLS/Databricks/MS_Learn/25_Administration/aad/01_Provision_identities_to_your_Azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory) - Provision identities to your Azure Databricks account using Microsoft Entra ID

[← overview](<_index.md>) · [Provisioning tips →](<02_Provisioning_tips.md>) · section 1/4 of [Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to provision users to Azure Databricks using Microsoft Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can sync account-level users and groups from your Microsoft Entra ID tenant to Azure Databricks using a SCIM provisioning connector.

Important

If you already have SCIM connectors that sync identities directly to your workspaces, you must disable those SCIM connectors when the account-level SCIM connector is enabled. See [Migrate workspace-level SCIM provisioning to the account level](<../scim.md#migrate>).

### Requirements

- Your Azure Databricks account must have the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- You must have the Cloud Application Administrator role in Microsoft Entra ID.
- Your Microsoft Entra ID account must be a Premium edition account to provision groups. Provisioning users is available for any Microsoft Entra ID edition.
- You must be an Azure Databricks account admin.

Note

To enable the account console and establish your first account admin, see [Establish your first account admin](<../admin_concepts/_index.md>).

### Step 1: Configure Azure Databricks

1. As an Azure Databricks account admin, log in to the Azure Databricks [account console](https://accounts.azuredatabricks.net).
2. Click **Security**.
3. Click the **Identity provider setup** tab.
4. In the **Identity management** section, click **Set up user provisioning**.

Copy the SCIM token and the Account SCIM URL. You will use these to configure your Microsoft Entra ID application.

Note

The SCIM token is restricted to the Account SCIM API `/api/2.1/accounts/{account_id}/scim/v2/` and cannot be used to authenticate to other Databricks REST APIs.

### Step 2: Configure the enterprise application

These instructions tell you how to create an enterprise application in the Azure portal and use that application for provisioning. If you have an existing enterprise application, you can modify it to [automate SCIM provisioning using Microsoft Graph](#automate-scim-provisioning-using-microsoft-graph). This removes the need for a separate provisioning application in the Azure Portal.

Follow these steps to enable Microsoft Entra ID to sync users and groups to your Azure Databricks account. This configuration is separate from any configurations you have created to sync users and groups to workspaces.

1. In your Azure portal, go to **Microsoft Entra ID > Enterprise Applications**.
2. Click **+ New Application** above the application list. Under **Add** from the gallery, search for and select **Azure Databricks SCIM Provisioning Connector**.
3. Enter a **Name** for the application and click **Add**.
4. Under the **Manage** menu, click **Provisioning**.
5. Set **Provisioning Mode** to Automatic.
6. Set the **SCIM API endpoint URL** to the Account SCIM URL that you copied earlier.
7. Set **Secret Token** to the Azure Databricks SCIM token that you generated earlier.
8. Click **Test Connection** and wait for the message that confirms that the credentials are authorized to enable provisioning.
9. Click **Save**.

### Step 3: Assign users and groups to the application

Users and groups assigned to the SCIM application will be provisioned to the Azure Databricks account. If you have existing Azure Databricks workspaces, Databricks recommends that you add all existing users and groups in those workspaces to the SCIM application.

Note

Microsoft Entra ID does not support the automatic provisioning of service principals to Azure Databricks. You can add service principals your Azure Databricks account following  [Add service principals to your account](<../manage_service_principals/_index.md>).

Microsoft Entra ID does not support the automatic provisioning of nested groups to Azure Databricks. Microsoft Entra ID can only read and provision users that are immediate members of the explicitly assigned group. As a workaround, explicitly assign (or otherwise scope in) the groups that contain the users who need to be provisioned. For more information, see [this page](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning).

1. Go to **Manage > Properties**.
2. Set **Assignment required** to **No**. Databricks recommends this option, which allows all users to sign in to the Azure Databricks account.
3. Go to **Manage > Provisioning**.
4. To start synchronizing Microsoft Entra ID users and groups to Azure Databricks, set the **Provisioning Status** toggle to **On**.
5. Click **Save**.
6. Go to **Manage > Users and groups**.
7. Click **Add user/group**, select the users and groups, and click the **Assign** button.
8. Wait a few minutes and check that the users and groups exist in your Azure Databricks account.

Users and groups that you add and assign will automatically be provisioned to the Azure Databricks account when Microsoft Entra ID schedules the next sync.

Note

If you remove a user from the account-level SCIM application, that user is deactivated from the account and from their workspaces, regardless of whether or not identity federation has been enabled.
