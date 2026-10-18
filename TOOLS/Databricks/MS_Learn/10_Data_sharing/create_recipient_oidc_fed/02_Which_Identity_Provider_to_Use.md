---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_oidc_fed/02_Which_Identity_Provider_to_Use"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Open ID Connect (OIDC) federation for OpenSharing recipients - Which Identity Provider to Use?

[← How does OIDC federation work in OpenSharing?](<01_How_does_OIDC_federation_work_in_O.md>) · [Create a recipient that uses an OIDC federation policy →](<03_Create_a_recipient_that_uses_an_OI.md>) · section 2/4 of [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use OIDC federation to enable non-Databricks recipients to authenticate to Azure Databricks to access OpenSharing shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use OIDC federation with either an internal or external identity provider, depending on your sharing scenario:

- **Internal Identity Provider (Provider-Managed)**

  - This is useful for sharing data within large organizations where different departments do not have direct Databricks access but share the same IdP.
  - This approach allows the provider to manage access on behalf of the recipient.
  - Security policies, such as MFA and role-based access control, are enforced by the provider's IdP.
- **External Identity Provider (Recipient-Managed)**

  - The provider sets up the sharing policy to trust the recipient's IdP.
  - The recipient organization retains full control over who can access the shared data.
  - Security policies, such as MFA and role-based access control, are enforced by the recipient's IdP.

### Authentication Scenario U2M or M2M

Secure Open Sharing with OIDC Token Federation supports both User-to-Machine (U2M) and Machine-to-Machine (M2M) authentication flows, enabling a wide range of secure data-sharing scenarios.

### User-to-Machine (U2M) Authentication

A user from the recipient organization authenticates using their IdP. If MFA is configured, it is enforced during login.

Once authenticated, users can access shared data using tools like Power BI or Tableau.
The data provider can define access policies that restrict data access to specific users or groups within the recipient organization, ensuring precise control over who can access shared resources.
The U2M client application (e.g., Power BI) uses the OAuth Authorization Code Grant flow to obtain access tokens from the IdP.

### Machine-to-Machine (M2M) Authentication

M2M is ideal for automated workloads, such as nightly jobs or background services, that require access without user interaction.
The recipient organization registers a Service Principal in its IdP. This service identity enables applications or scripts to securely access resources programmatically.
No secrets or credentials are exchanged between Databricks, the provider, or the recipient. All secret management remains internal to each organization.
M2M clients, such as the Python OpenSharing Client or Spark OpenSharing Client, use the OAuth Client Credentials Grant flow to retrieve access tokens from the IdP.
