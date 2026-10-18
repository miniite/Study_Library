---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_recipients/02_View_recipient_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data recipients for OpenSharing - View recipient details

[← Grant the recipient access to a share + View recipients](<01_Grant_the_recipient_access_to_a_sh.md>) · [View a recipient's share permissions →](<03_View_a_recipient_s_share_permissio.md>) · section 2/7 of [Manage data recipients for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Manage OpenSharing recipients in Azure Databricks: view recipients, grant share access, update properties, restrict access with IP lists, and delete recipients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view details about a recipient, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `DESCRIBE RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: Metastore admin, user with the `USE RECIPIENT` privilege, or the recipient object owner.

Details include:

- The recipient's creator, creation timestamp, comments, and authentication type (`DATABRICKS`, `TOKEN`, `EMAIL`, `OAUTH_CLIENT_CREDENTIALS`, or `OIDC_FEDERATION`). The `EMAIL` type wraps a `DATABRICKS` or `TOKEN` connection; see [Manage email recipients](#manage-email-recipients).
- If the recipient uses Databricks-to-Open sharing with bearer tokens: token lifetime, activation link, activation status (whether the credential has been downloaded), and IP access lists, if assigned.
- If the recipient uses Databricks-to-Open sharing with OIDC federation: recipient endpoint, MTLS endpoint, federation policies, and IP access lists, if assigned.
- If the recipient uses Databricks-to-Databricks sharing: the cloud, region, and metastore ID of the recipient's Unity Catalog metastore, as well as activation status.
- Recipient properties, including custom properties. See [Manage recipient properties](#properties).

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients**, and select the recipient.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
DESCRIBE RECIPIENT <recipient-name>;
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks recipients get <recipient-name>
```
