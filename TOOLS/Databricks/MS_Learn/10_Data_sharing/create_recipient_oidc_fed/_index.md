---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_oidc_fed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Open ID Connect (OIDC) federation for OpenSharing recipients

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use OIDC federation to enable non-Databricks recipients to authenticate to Azure Databricks to access OpenSharing shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how data providers in Azure Databricks can federate authentication to an identity provider (IdP) to govern access to OpenSharing shares created in Azure Databricks.
This authentication flow uses OIDC federation, allowing JSON Web Tokens (JWTs) issued by the recipient's IdP as short-lived OAuth tokens authenticated by Azure Databricks.
This [Databricks-to-open sharing](<../share_data_databricks.md>) authentication method is designed for recipients who do not have access to a Unity Catalog-enabled Databricks workspace.

In OIDC Federation, the recipient's IdP is responsible for issuing JWT tokens and enforcing security policies, such as Multi-Factor Authentication (MFA). Likewise, the lifetime of the JWT token is governed by the recipient's IdP.

Databricks does not generate or manage these tokens. It only federates authentication to the recipient's IdP and validates the JWT against the recipient's configured federation policy.
Data providers can also choose to federate authentication to their own IdP when sharing data internally with other users or departments within their organization.

OIDC federation is an alternative to using long-lived Azure Databricks-issued bearer tokens to connect non-Databricks recipients to providers. It enables fine-grained access control, supports MFA, and reduces security risks by eliminating the need for recipients to manage and secure shared credentials.

For information about using bearer tokens to manage authentication to shares instead, see [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<../create_recipient_token/_index.md>).

## Sections (read in order)

1. [How does OIDC federation work in OpenSharing?](<01_How_does_OIDC_federation_work_in_O.md>)
2. [Which Identity Provider to Use?](<02_Which_Identity_Provider_to_Use.md>)
3. [Create a recipient that uses an OIDC federation policy](<03_Create_a_recipient_that_uses_an_OI.md>)
4. [Share with Iceberg recipient](<04_Share_with_Iceberg_recipient.md>)
