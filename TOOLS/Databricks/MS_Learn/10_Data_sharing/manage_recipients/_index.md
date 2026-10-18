---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_recipients"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data recipients for OpenSharing

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage OpenSharing recipients in Azure Databricks: view recipients, grant share access, update properties, restrict access with IP lists, and delete recipients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how providers manage existing OpenSharing recipients in Azure Databricks. A *recipient* is the named object that represents the identity of a user or group with whom you share data.

If you are a data recipient looking to manage a provider object you imported from a credential file, see [Manage OpenSharing providers for data recipients](<../manage_provider/_index.md>) instead.

To create a recipient, see [Create data recipients for OpenSharing (Databricks-to-Databricks sharing)](<../create_recipient.md>), [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<../create_recipient_token/_index.md>), or [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<../create_recipient_oidc_fed/_index.md>). To manage shares, see [Manage shares for OpenSharing](<../manage_share/_index.md>).

## Sections (read in order)

1. [Grant the recipient access to a share + View recipients](<01_Grant_the_recipient_access_to_a_sh.md>)
2. [View recipient details](<02_View_recipient_details.md>)
3. [View a recipient's share permissions](<03_View_a_recipient_s_share_permissio.md>)
4. [Update a recipient](<04_Update_a_recipient.md>)
5. [Manage email recipients](<05_Manage_email_recipients.md>)
6. [Manage recipient properties](<06_Manage_recipient_properties.md>)
7. [Delete a recipient](<07_Delete_a_recipient.md>)
