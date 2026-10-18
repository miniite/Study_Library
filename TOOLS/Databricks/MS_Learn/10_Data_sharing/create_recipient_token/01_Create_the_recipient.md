---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_token/01_Create_the_recipient"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing) - Create the recipient

[← overview](<_index.md>) · [Send the recipient their connection information →](<02_Send_the_recipient_their_connectio.md>) · section 1/3 of [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Azure Databricks to create OpenSharing recipients who do not have access to a Unity Catalog-enabled Databricks workspace and grant those recipients access to securely shared data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a recipient for Databricks-to-Open sharing, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `CREATE RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor. To create a recipient with the REST API, including an email recipient, see [Create a recipient](https://docs.databricks.com/api/workspace/recipients/create) in the REST API reference.

**Permissions required**: Metastore admin or user with the `CREATE RECIPIENT` privilege for the Unity Catalog metastore where the data you want to share is registered.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **New recipient**.
4. Choose how your recipient can access their shares:

   - **Share using email** (Beta): This sends an email to the recipient so they can download the credential file and read the shared data. See [email sharing](<../opensharing/_index.md>) for details and limitations.

     1. Enter the **Recipient name** and their **Email address**.
     2. For **Configure how this share can be consumed**, select **Any supported OpenSharing client** or **Limit to Token recipients**. **Any supported OpenSharing client** allows your recipient to download a credential file and access the share on Azure Databricks.
     3. The token lifetime defaults to the metastore setting. See [Modify the recipient token lifetime](#modify-recipient-token-lifetime).

     Note

     When sharing using email, [granting share access](#grant) is what sends the invitation. OpenSharing emails the recipient a secure activation link to download the credential file. The credential file can be downloaded only one time by the recipient.
   - **Share using sharing identifier**: This generates a credential file that you must manually share with your recipient.

     1. Enter the **Recipient name**.
     2. Select **Open**.
     3. (Optional) Set the **Token lifetime** expiration time (in seconds, minutes, hours, or days from recipient creation time).
        Leave **Set expiration** selected to set an expiration time. Tokens are valid for a maximum of one year after creation.

        If you select **Set expiration** and leave the field blank, the token lifetime defaults to the recipient token lifetime value set in the metastore configuration. See [Modify the recipient token lifetime](#modify-recipient-token-lifetime). For information about changing the token lifetime and rotating tokens, see [Manage recipient tokens](#rotate-credential).
     4. (Optional) Enter a description for your recipient.
5. Click **Create**.
6. If you did not use email sharing, copy the activation link.

   Alternatively, you can get the activation link later. See [Send the recipient their connection information](#get-activation-link).
7. (Optional) Create custom **Recipient properties**.

   On the recipient **Overview** tab, click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to **Recipient properties**. Then add a property name (**Key**) and **Value**. For details, see [Manage recipient properties](<../manage_recipients/_index.md>).

### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE RECIPIENT [IF NOT EXISTS] <recipient-name>
[COMMENT "<comment>"];
```

You can also add custom properties for the recipient. For details, see [Manage recipient properties](<../manage_recipients/_index.md>).

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks recipients create <recipient-name>
```

You can also add custom properties for the recipient. For details, see [Manage recipient properties](<../manage_recipients/_index.md>).

Output includes the `activation_url` that you share with the recipient.

The recipient is created with the `authentication_type` of `TOKEN`.

Note

When you create the recipient, you have the option to limit recipient access to a restricted set of IP addresses. You can also add an IP access list to an existing recipient. See [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../access_list.md>).
