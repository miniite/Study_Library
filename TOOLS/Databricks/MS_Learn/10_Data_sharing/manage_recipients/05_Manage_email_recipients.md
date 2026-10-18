---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_recipients/05_Manage_email_recipients"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data recipients for OpenSharing - Manage email recipients

[← Update a recipient](<04_Update_a_recipient.md>) · [Manage recipient properties →](<06_Manage_recipient_properties.md>) · section 5/7 of [Manage data recipients for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Manage OpenSharing recipients in Azure Databricks: view recipients, grant share access, update properties, restrict access with IP lists, and delete recipients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, an account admin on the provider's account must enable **OpenSharing by email** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

When you invite a recipient by email, OpenSharing creates a parent recipient with the authentication type `EMAIL`. The parent's underlying connection is represented by one or more child recipients:

- A `TOKEN` child for open sharing.
- A `DATABRICKS` child for Databricks-to-Databricks sharing.

You manage the parent recipient. You can't edit a child recipient directly, and changes made to the parent propagate to its children. However, you can delete an individual child recipient.

After the recipient is created, you see the connection status of each child recipient:

- Pending: The `TOKEN` recipient received the email but has not downloaded the credential file.
- Activated: The `TOKEN` or `DATABRICKS` recipient has accessed the share.
- Expired: The `TOKEN` recipient's token has expired. Rotate the token to ensure the recipient can still access shared data.

To refresh or rotate a `TOKEN` recipient's token, see [Manage recipient tokens](<../create_recipient_token/_index.md>).

To resend an invitation for a share the recipient already has, delete the recipient, create it again, and grant access to the share. See [email sharing limitations](<../opensharing/_index.md>) for the full list.
