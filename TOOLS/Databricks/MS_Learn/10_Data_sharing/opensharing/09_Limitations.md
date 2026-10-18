---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - Limitations

[← OpenSharing FAQs](<08_OpenSharing_FAQs.md>) · [overview ↑](<_index.md>) · section 9/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following limitations when you use OpenSharing to share data and AI assets.

### Sharing by email invitation

Sharing by email invitation is not supported in the following scenarios:

- **OIDC federation**: Email invitations don't support OIDC federation. See [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<../create_recipient_oidc_fed/_index.md>).
- **Groups and service principals**: An email invitation must go to an individual user's email address, so it can't represent a group or a service principal.
- **A different accepting Azure Databricks identity**: For Databricks-to-Databricks sharing, the person who accepts must sign in with a Azure Databricks account whose email matches the invited address.

OpenSharing by email has the following limitations:

- An email invitation is tied to a single email address and can't be forwarded. The recipient must accept it while signed in as that user.
- Each email recipient maps to one email address, and you can't create a second email recipient for the same address.
- To accept a Databricks-to-Databricks invitation, the recipient needs the `CREATE PROVIDER` privilege on their metastore, and the `CREATE CATALOG` privilege to mount the shared data into a catalog.
- For Databricks-to-Databricks sharing, a single email invitation can be accepted by up to 10 metastores.
- An open sharing invitation uses a single credential file that the recipient can download only one time.
- You can't resend an invitation for a share the recipient already has, but granting access to a new share sends a new email. See [Manage email recipients](<../manage_recipients/05_Manage_email_recipients.md#manage-email-recipients>).
- The `CREATE RECIPIENT` SQL command and the Databricks CLI don't support email sharing.

### Table format and feature support

**Format requirements:**

- Tabular data must be in [Delta](<../../21_Tables/delta/_index.md>) or [managed Iceberg](<../../21_Tables/managed/_index.md>) table format. You can easily convert Parquet tables to Delta, and back again. See [CONVERT TO DELTA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-convert-to-delta).
- OpenSharing can only read tables with Iceberg reads enabled as Delta tables.

**Unsupported tables:**

- Providers can't share tables that use liquid clustering with partition filtering.
- Providers can't share R2 tables with V2 checkpoint.
- Providers can't share tables with collations enabled.
- Providers can't share tables with row filters or column masks.
- Providers can't share `SHALLOW CLONE` tables. Azure Databricks does not support presigning URLs for Delta logs that reference absolute paths.
- [Foreign key constraints](<../../21_Tables/constraints.md>) are not available in shared tables.

- Pre-signed URL access doesn't support managed or external Delta tables stored in OneLake. To share these tables, recipients must read them using cloud tokens. See [Cloud token eligibility](<../create_share/03_Add_tables_to_a_share.md#cloud-token-eligibility>).

### Databricks-to-Databricks sharing only

The following assets can only be shared using the Databricks-to-Databricks sharing flow:

- Notebook sharing. See [Add notebook files to a share](<../create_share/_index.md>) and [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).
- Volume sharing. See [Add volumes to a share](<../create_share/_index.md>) (for providers) and [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).
- Model sharing. See [Add models to a share](<../create_share/_index.md>) (for providers) and [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).
- Metric view sharing. See [Add metric views to a share](<../create_share/_index.md>) (for providers) and [Read shared metric views](<../read_data_databricks/_index.md>) (for recipients).

### Views

- Shareable views must be defined on Delta tables, foreign tables, or other shareable views. See [Add views to a share](<../create_share/_index.md>) (for providers) and [Read shared views](<../read_data_databricks/_index.md>) (for recipients).

### Streaming

- OpenSharing doesn't support changing `responseFormat` while a streaming source is running or during streaming restarts.

### Recipient metadata

- The tables in `information_schema` from a shared catalog reflect metadata stored in Unity Catalog. This metadata is updated from the provider only when you query the shared table directly or run a command such as [DESCRIBE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table). Until then, `information_schema` might appear stale compared to the provider's data.

### Resource and technical limits

- There are limits on the number of files in metadata allowed for a shared table. To learn more, see [Resource limit exceeded errors](<../troubleshooting.md#resource-limits>).
- Schemas named `information_schema` cannot be imported into a Unity Catalog metastore, because that schema name is reserved in Unity Catalog.

See also [Delta Lake feature support matrix](#delta-matrix).

### Cascade deletes bypass share protection

Deleting a parent object, such as a catalog or schema, triggers a cascade delete of its child objects, even if those child objects are included in active shares. After a cascade delete removes an asset, you can't re-add an asset with the same name to the share.

To avoid this issue, remove assets from all shares before you delete their parent objects.

## Resource quotas

Azure Databricks enforces resource quotas on all OpenSharing securable objects. These quotas are listed in [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). If you expect to exceed these resource limits, contact your Azure Databricks account team.

You can monitor your quota usage using the Unity Catalog resource quotas APIs. See [Monitor your usage of Unity Catalog resource quotas](https://learn.microsoft.com/en-us/azure/databricks/resources/manage-resource-quotas).

## Additional resources

- [Enable your Databricks account for OpenSharing](<../set_up.md>)
- [Create shares](<../create_share/_index.md>)
- [Create recipients](<../create_recipient.md>)
- Learn more about the [Databricks-to-Open sharing](<../share_data_open.md>) and [Databricks-to-Databricks](<../share_data_databricks.md>) sharing models
- [Learn how recipients access shared data](<../recipient/_index.md>)
