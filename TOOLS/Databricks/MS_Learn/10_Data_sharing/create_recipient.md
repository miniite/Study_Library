---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create data recipients for OpenSharing (Databricks-to-Databricks sharing)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Databricks to create OpenSharing recipients who are on other Databricks workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to create recipients in OpenSharing, when the recipients are on a Azure Databricks workspace that is enabled for [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>). To view, update, delete, grant share access, manage properties, or restrict access with IP lists for an existing recipient, see [Manage data recipients for OpenSharing](<manage_recipients/_index.md>).

A recipient is the named object that represents the identity of a user or group of users who consume shared data. The way you create recipients differs depending on whether or not your recipient has access to a Azure Databricks workspace that is enabled for Unity Catalog:

- Recipients with access to a Unity Catalog-enabled Azure Databricks workspace:

  You can create a recipient object with a secure connection managed by Azure Databricks. This sharing mode is called *Databricks-to-Databricks sharing*, and it is documented in this page.
- Recipients without access to a Unity Catalog-enabled Azure Databricks workspace:

  You must use *open sharing*, with a secure connection that you manage using token-based authentication (either bearer tokens or OAuth federation). For information about creating Databricks-to-Open sharing recipients, see [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<create_recipient_oidc_fed/_index.md>) or [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<create_recipient_token/_index.md>).

For more information about these two sharing modes and when to choose which, see [Databricks-to-Open sharing versus Databricks-to-Databricks sharing](<opensharing/_index.md>).

## Requirements

To create a recipient:

- You must have the `CREATE RECIPIENT` privilege for the Unity Catalog metastore where the data you want to share is registered.
- You must create the recipient using an Azure Databricks workspace that has that Unity Catalog metastore attached.
- If you use a Databricks notebook to create the recipient, your compute must use Databricks Runtime 11.3 LTS or above and either standard or dedicated access mode (formerly shared and single user access modes).

For permissions required for other recipient operations (view, update, delete, grant share access, manage properties), see [Manage data recipients for OpenSharing](<manage_recipients/_index.md>).

## Create a recipient object for Azure Databricks users

If your data recipient has access to a Azure Databricks workspace that has been [enabled for Unity Catalog](<../27_Unity_Catalog/enable_workspaces.md>), you can create a recipient object with an authentication type of `DATABRICKS`.

A recipient object with the authentication type of `DATABRICKS` represents a data recipient on a particular Unity Catalog metastore, identified in the recipient object definition by a *sharing identifier* string consisting of the metastore's cloud, region, and UUID. The data shared with this recipient can be accessed only on that metastore.

To create a recipient for Databricks-to-Databricks sharing, use the Catalog Explorer, the Databricks CLI, or the `CREATE RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor. To create a recipient with the REST API, including an email recipient, see [Create a recipient](https://docs.databricks.com/api/workspace/recipients/create) in the REST API reference.

**Permissions required**: Metastore admin or user with the `CREATE RECIPIENT` privilege for the Unity Catalog metastore where the data you want to share is registered.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **New recipient**.
4. Choose how your recipient can access their shares:

   - **Share using email** (Beta): This sends an email to the recipient, prompting them to log in to their Azure Databricks account and select the desired metastore. The recipient must sign in with a Azure Databricks account that uses the invited email address. For more information and limitations, see [email sharing](<opensharing/_index.md>).

     1. Enter the **Recipient name**.
     2. Enter the recipient's email address.
     3. For **Configure how this share can be consumed**, select **Any supported OpenSharing client** or **Limit to Databricks recipients**. **Any supported OpenSharing client** allows your recipient to download a credential file and access the share on Azure Databricks.
     4. (Optional) Under **Allowed metastores (via sharing ID)**, click **Add metastore** and enter a sharing identifier to limit which Azure Databricks metastores can accept the invitation.

     Note

     When you add a recipient to a share, OpenSharing emails the recipient a secure activation link, and sends a new email each time you add them to another share. Re-granting a share that a recipient already has doesn't trigger a duplicate email. See [Manage access to OpenSharing data shares (for providers)](<grant_access.md>).
   - **Share using sharing identifier**: You need to ask for and input the recipient's sharing identifier.

     1. Enter the **Recipient name**.
     2. For **Recipient type**, select **Databricks**.
     3. Enter the recipient's **Sharing identifier**.

        Use the entire sharing identifier string in the format `<cloud>:<region>:<uuid>`. For example, `aws:us-west-2:19a84bee-54bc-43a2-87de-023d0ec16016`.
     4. (Optional) Enter a comment.
5. Click **Create**.
6. (Optional) Create custom **Recipient properties**.

   On the recipient **Overview** tab, click the ![Edit icon](<../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to **Recipient properties**. Then add a property name (**Key**) and **Value**. For details, see [Manage recipient properties](<manage_recipients/_index.md>).

### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE RECIPIENT [IF NOT EXISTS] <recipient-name>
USING ID '<sharing-identifier>'
[COMMENT "<comment>"];
```

Use the entire sharing identifier string in the format `<cloud>:<region>:<uuid>`. For example, `aws:eu-west-1:g0c979c8-3e68-4cdf-94af-d05c120ed1ef`.

You can also add custom properties for the recipient. For details, see [Manage recipient properties](<manage_recipients/_index.md>).

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace the placeholder values:

- `<recipient-name>`: The name of the recipient.
- `<sharing-identifier>`: The entire sharing identifier string in the format `<cloud>:<region>:<uuid>`. For example, `aws:eu-west-1:g0c979c8-3e68-4cdf-94af-d05c120ed1ef`.
- `<authentication-type>`: Set to `DATABRICKS` when a sharing identifier string in the format `<cloud>:<region>:<uuid>` is provided for `<sharing-identifier>`.

```bash
databricks recipients create <recipient-name> <authentication-type> --sharing-code <sharing-identifier>
```

You can also add custom properties for the recipient. For details, see [Manage recipient properties](<manage_recipients/_index.md>).

The recipient is created with the `authentication_type` of `DATABRICKS`.

## Additional resources

- [Manage access to OpenSharing data shares (for providers)](<grant_access.md>) — Grant the recipient access to one or more shares.
- [Manage data recipients for OpenSharing](<manage_recipients/_index.md>) — View, update, delete, manage properties, or restrict access for an existing recipient.
- [Create shares for OpenSharing](<create_share/_index.md>) — Create the shares you want to grant the recipient access to.
