---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/sharing_over_oidc_u2m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Open ID Connect (OIDC) federation in a U2M flow

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use user-to-machine (U2M) OIDC federation to enable non-Databricks recipients to access Databricks-provided OpenSharing shares
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how data recipients can use a 'user-to-machine' (U2M) application (e.g, Power BI) to establish access to OpenSharing shares created in Azure Databricks using Open ID Connect (OIDC) federation.
The "user-to-machine" (U2M) authentication flow uses OIDC federation, allowing JSON Web Tokens (JWTs) issued by the recipient's IdP to be used as short-lived OAuth tokens that are authenticated by Azure Databricks.
This [Databricks-to-open sharing](<../share_data_databricks.md>) authentication method is designed for recipients who do not have access to a Unity Catalog-enabled Databricks workspace.

In OIDC Federation, the recipient's IdP is responsible for issuing JWT tokens and enforcing security policies, such as Multi-Factor Authentication (MFA). Likewise, the lifetime of the JWT token is governed by the recipient's IdP.
Databricks does not generate or manage these tokens. It only federates authentication to the recipient's IdP and validates the JWT against the recipient's configured federation policy.
Data providers can also choose to federate authentication to their own IdP when sharing data internally with other users or departments within their organization.

OIDC federation is an alternative to using long-lived Azure Databricks-issued bearer tokens to connect non-Databricks recipients to providers. It enables fine-grained access control, supports MFA, and reduces security risks by eliminating the need for recipients to manage and secure shared credentials.
For information about using bearer tokens to manage authentication to shares instead, see [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<../create_recipient_token/_index.md>).

This page is for recipients using "user-to-machine" (U2M) applications (e.g., Power BI or Tableau). For information about how providers can enable OIDC federation for recipients in Azure Databricks, see [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<../create_recipient_oidc_fed/_index.md>). For information about the "machine-to-machine" (M2M) OAuth Client Credentials flow, see [Read data shared using Open ID Connect (OIDC) federation in an M2M flow](<../sharing_over_oidc_m2m.md>).

This page explains how data recipients can use their own identity provider (IdP) to access OpenSharing shares created in Databricks.

## Sections (read in order)

1. [Overview of the user-to-machine (U2M) authentication flow using OIDC token federation + Get the OIDC policy field values from Entra ID](<01_Overview_of_the_user_to_machine_U2.md>)
2. [Access the shared data using Power BI](<02_Access_the_shared_data_using_Power.md>)
