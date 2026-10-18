---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_token/02_Send_the_recipient_their_connectio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing) - Send the recipient their connection information

[← Create the recipient](<01_Create_the_recipient.md>) · [Manage recipient tokens →](<03_Manage_recipient_tokens.md>) · section 2/3 of [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use Azure Databricks to create OpenSharing recipients who do not have access to a Unity Catalog-enabled Databricks workspace and grant those recipients access to securely shared data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instruct the recipient to download the credential file and access the shared data.

Recipients can download the credential file only one time. The downloaded credential should be treated as a secret and must not be shared outside of the organization. If you have concerns that a credential may have been handled insecurely, you can [rotate a recipient's credential](#rotate-credential) at any time. For more information about managing credentials to ensure secure recipient access, see [Security considerations for tokens](#security-considerations).

### Send using email

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, an account admin on the provider's account must enable **OpenSharing by email** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

Your recipient can access and download the credential file from the email. See [email sharing limitations](<../opensharing/_index.md>).

### Send using a sharing identifier

Use a secure channel to share the activation link and a link to [instructions for using it](<../recipient/_index.md>).

If you need to access the activation link, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `DESCRIBE RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

If the recipient has already downloaded the credential file, the activation link is not returned or displayed.

**Permissions required**: Metastore admin, user with the `USE RECIPIENT` privilege, or the recipient object owner.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients**, and select the recipient.
4. On the recipient details page, copy the **Activation link**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
DESCRIBE RECIPIENT <recipient-name>;
```

Output includes the `activation_link`.

#### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks recipients get <recipient-name>
```

Output includes the `activation_url`.

## Grant the recipient access to a share

After you've created the recipient and [created shares](<../create_share/_index.md>), you can grant the recipient access to those shares.

To grant share access to recipients, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `GRANT ON SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: One of the following:

- Metastore admin.
- Delegated permissions or ownership on both the share and the recipient objects ((`USE SHARE` + `SET SHARE PERMISSION`) or share owner) AND (`USE RECIPIENT` or recipient owner).

For instructions, see [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>).
