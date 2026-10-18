---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_token"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Databricks to create OpenSharing recipients who do not have access to a Unity Catalog-enabled Databricks workspace and grant those recipients access to securely shared data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create OpenSharing recipients who do not have access to a Unity Catalog-enabled Databricks workspace and grant those recipients access to securely shared data using bearer tokens. This authentication flow, along with the Open ID Connect (OIDC) token federation authentication flow, is called *open sharing*.

Here's how it works:

1. As a data provider, you create the recipient object in your Unity Catalog metastore.
2. When you create the recipient object, you select the bearer token method, and Azure Databricks generates a token and a credential file that includes the token. Then, choose whether Azure Databricks emails the recipient or you share the credential file manually using an activation link.

   The recipient object has the authentication type of `TOKEN`. You can refresh and revoke the token as needed.
3. The recipient downloads the credential file from the activation link or from the email. They use the credential file to authenticate and get read access to the shared data.

The OIDC federation flow is an alternative to the bearer token flow described in this page. But you can't grant the recipient access using an email. For details, see [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<../create_recipient_oidc_fed/_index.md>).

Important

All Databricks-to-Open sharing recipient tokens issued before December 8, 2025, with expiration dates after December 8, 2026, or with no expiration date, automatically expire on December 8, 2026. If you currently use recipient tokens with long or unlimited lifetimes, review your integrations and renew tokens as needed to avoid breaking changes after this date.

## Sections (read in order)

1. [Create the recipient](<01_Create_the_recipient.md>)
2. [Send the recipient their connection information](<02_Send_the_recipient_their_connectio.md>)
3. [Manage recipient tokens](<03_Manage_recipient_tokens.md>)
