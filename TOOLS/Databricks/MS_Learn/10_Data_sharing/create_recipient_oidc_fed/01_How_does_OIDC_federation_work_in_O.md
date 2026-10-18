---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_oidc_fed/01_How_does_OIDC_federation_work_in_O"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Open ID Connect (OIDC) federation for OpenSharing recipients - How does OIDC federation work in OpenSharing?

[← overview](<_index.md>) · [Which Identity Provider to Use? →](<02_Which_Identity_Provider_to_Use.md>) · section 1/4 of [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use OIDC federation to enable non-Databricks recipients to authenticate to Azure Databricks to access OpenSharing shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. When the data provider creates the recipient in OpenSharing on Azure Databricks, they configure an OIDC token federation policy that specifies the issuer URL of the recipient IdP, such as Microsoft Entra ID or Okta, and defines the recipient user, group, service principal or OAuth application that should have access to the share.
2. Azure Databricks generates an OIDC profile web portal URL, based on the policy, and the provider shares that URL with the recipient.

   The end user copies the endpoint URL or downloads the profile file, depending on their preferred platform, and provides the URL or profile file to the platform on which they will query the shared data. This shared profile file downloaded from Databricks OIDC portal web does not contain any sensitive information.

   - For user-to-machine (U2M) authentication, the recipient inputs the recipient endpoint from the OIDC profile web portal into their U2M application.
   - For machine-to-machine (M2M) authentication, the recipient application developer downloads the profile file and references it in the recipient client app.
3. When the recipient attempts to access shared data using their preferred platform, the authentication is federated to their IdP.

   Databricks does not generate or manage any tokens or credentials. Instead, the recipient's IdP generates a JWT containing identity claims. The lifetime of this short-lived token is enforced by the recipient's IdP.
   The OpenSharing service then validates the JWT against the recipient's policy to ensure it matches the expected claims, including issuer, audience, and subject. If the validation is successful, the request is authenticated, and access is granted based on Unity Catalog permissions.

## Requirements

To create a recipient, you must meet the following requirements:

- You must have the `CREATE RECIPIENT` privilege for the Unity Catalog metastore where the data you want to share is registered.
- You must create the recipient using an Azure Databricks workspace that has that Unity Catalog metastore attached.
- If you use a Databricks notebook to create the recipient, your compute must use Databricks Runtime 11.3 LTS or above and either standard or dedicated access mode (formerly shared and single user access modes).
