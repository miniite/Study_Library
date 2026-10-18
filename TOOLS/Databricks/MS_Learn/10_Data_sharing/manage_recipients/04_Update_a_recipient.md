---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_recipients/04_Update_a_recipient"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data recipients for OpenSharing - Update a recipient

[← View a recipient's share permissions](<03_View_a_recipient_s_share_permissio.md>) · [Manage email recipients →](<05_Manage_email_recipients.md>) · section 4/7 of [Manage data recipients for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Manage OpenSharing recipients in Azure Databricks: view recipients, grant share access, update properties, restrict access with IP lists, and delete recipients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To update a recipient, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `ALTER RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Properties you can update include recipient name, owner, comment, and custom properties.

**Permissions required**: You must be a metastore admin or owner of the recipient object to update the owner. You must have the `CREATE RECIPIENT` privilege *and* be the owner to update the name. You must be the owner to update the comment or custom properties.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients**, and select the recipient.
4. On the recipient details page:

   - Update the owner.
   - Edit or add a comment.
   - Rename the recipient.

     Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Rename**.
   - Edit, remove, or add custom **Recipient properties**.

     Click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to **Recipient properties**. Then add a property name (**Key**) and **Value**. For details, see [Manage recipient properties](#properties).
   - Token-authenticated recipients only:

     - View and copy the **Authentication link**. See [Send the recipient their connection information](<../create_recipient_token/_index.md>)
     - Under **Token Management**, rotate or update the bearer token. See [Manage recipient tokens](<../create_recipient_token/_index.md>).
   - OIDC federated recipients only:

     - Under **OIDC federation policies**, click **Add policies**. See [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<../create_recipient_oidc_fed/_index.md>).
     - View and copy **Recipient endpoint** and **Recipient MTLS endpoint**.

### SQL

Run one or more of the following commands in a notebook or the Databricks SQL query editor.

```sql
ALTER RECIPIENT <recipient-name> RENAME TO <new-recipient-name>;

ALTER RECIPIENT <recipient-name> OWNER TO <new-owner>;

COMMENT ON RECIPIENT <recipient-name> IS "<new-comment>";

ALTER RECIPIENT <recipient-name> SET PROPERTIES ( <property-key>  =  property_value [, ...] )

ALTER RECIPIENT <recipient-name> UNSET PROPERTIES ( <property-key> [, ...] )
```

For more information about properties, see [Manage recipient properties](#properties).

### CLI

Create a JSON file that includes an update to the recipient name, comment, owner, IP access list, or custom properties.

```json
{
  "name": "new-recipient-name",
  "owner": "someone-else@example.com",
  "comment": "something new",
  "ip_access_list": {
    "allowed_ip_addresses": ["8.8.8.8", "8.8.8.4/10"]
  },
  "property": {
    "country": "us",
    "id": "001"
  }
}
```

Then run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace `<recipient-name>` with the current recipient name and replace `update-recipient-settings.json` with the filename of the JSON file.

```bash
databricks recipients update --json-file update-recipient-settings.json
```

For more information about properties, see [Manage recipient properties](#properties).

## (Optional) Restrict recipient access using access lists

You can limit recipient access to a restricted set of IP addresses for Databricks-to-Open sharing recipients. See [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../access_list.md>).
