---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/04_How_do_provider_admins_set_up_Open"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - How do provider admins set up OpenSharing and share data?

[← Databricks-to-Open sharing versus Databricks-to-Databricks sharing](<03_Databricks_to_Open_sharing_versus.md>) · [How do recipients access the shared data? →](<05_How_do_recipients_access_the_share.md>) · section 4/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section gives an overview of how providers can enable OpenSharing and initiate sharing from a Unity Catalog-enabled Azure Databricks workspace. For open-source OpenSharing, see [the open source project](https://go.delta.io/sharing).

Databricks-to-Databricks sharing between Unity Catalog metastores in the same account is always enabled. To share with Azure Databricks workspaces in other accounts or with non-Databricks clients, a provider with Azure Databricks account admin or metastore admin privileges does the following:

1. Enable OpenSharing on the Unity Catalog metastore that manages the data.

   Note

   You do not need to enable OpenSharing on your metastore if you intend to use OpenSharing to share data only with users on other Unity Catalog metastores in your account. Metastore-to-metastore sharing within a single Azure Databricks account is enabled by default.

   See [Enable OpenSharing on a metastore](<../set_up.md#enable>).
2. Create a share and add data to it. See [Create shares for OpenSharing](<../create_share/_index.md>).
3. Create a recipient. The provider can share access credentials by email, making it easier for the recipient to access shared data.

   See [Create data recipients for OpenSharing (Databricks-to-Databricks sharing)](<../create_recipient.md>).

   If your recipient is not a Azure Databricks user, or does not have access to a Azure Databricks workspace that is enabled for Unity Catalog, you must use [Databricks-to-Open sharing](#open). You can either generate bearer-token-based credentials for that recipient or use OIDC federation.
4. Grant your recipients access to the data. See [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>).

Tip

Use yourself as a test recipient to try out the setup process.

### OpenSharing by email

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, an account admin on the provider's account must enable **OpenSharing by email** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

OpenSharing providers use email sharing to invite a recipient using the recipient's email address, instead of first collecting the recipient's sharing identifier for Databricks-to-Databricks sharing or manually delivering a credential file for open sharing. It isn't a new sharing protocol or authentication type. It's a delivery method layered on the recipient that you create.

When you create the recipient, you choose which connection methods the invitation allows: Azure Databricks, open sharing, or either one. Email invitations don't support OIDC federation.

Email sharing simplifies setup for the provider:

- You only need the recipient's email address. You don't have to ask the recipient for their metastore sharing identifier before you create the recipient, or find a secure channel to hand off a credential file.
- OpenSharing delivers the secure activation link when you grant access, so you don't manage that hand-off yourself.
- If you allow both connection methods, the same invitation lets the recipient connect through Azure Databricks or through open sharing, whichever suits their environment.

The create, grant, and access steps are the same ones that any recipient uses:

1. Create the recipient and provide their email address. For Databricks-to-Databricks recipients, see [Create data recipients for OpenSharing (Databricks-to-Databricks sharing)](<../create_recipient.md>). For open recipients, see [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<../create_recipient_token/_index.md>).
2. Grant the recipient access to a share, which also triggers OpenSharing to email the recipient a secure activation link. See [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>).
3. The recipient follows the link to accept the invitation and read the shared data. See [Get access to the data shared with you](<../recipient/_index.md>).

For a full list of limitations, see [Sharing by email invitation](#email-sharing-limitations).
