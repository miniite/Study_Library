---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals_1f882c/03_Optional_Step_3_Create_a_Microsoft"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision a service principal by using Terraform - (Optional) Step 3: Create a Microsoft Entra ID access token for a Microsoft Entra ID service principal

[← Step 2: Add the service principal to the Azure Databricks workspace](<02_Step_2_Add_the_service_principal_t.md>) · [overview ↑](<_index.md>) · section 3/3 of [Provision a service principal by using Terraform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Terraform to provision service principals for Azure Databricks automation scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks doesn't recommend manually creating Microsoft Entra ID tokens. They expire within one hour and require manual replacement. Instead, use tools or SDKs with [unified authentication](<../unified_auth.md>) to handle token management automatically.

If you need to manually create a Microsoft Entra ID token for a Microsoft Entra ID service principal, gather the following information, and then follow the instructions in [Generate a token](<../aad_token_manual/02_Get_tokens_for_service_principals.md#generate-a-token>):

- The tenant ID for your Microsoft Entra ID service principal, which you will use as the Tenant ID / **Directory (tenant) ID** / `<tenant-id>` in the instructions. To get the tenant ID, see [Create a service principal](<../aad_token_manual/02_Get_tokens_for_service_principals.md#create-a-service-principal>).
- The `databricks_service_principal_application_id` value from Step 2, which you will use as the Client ID / **Application (client) ID** / `<client-id>` in the instructions.
- The `azure_client_secret` value from Step 1, which you will use as the Client secret / **Value** / `<client-secret>` in the instructions.

After you create the Microsoft Entra ID token, copy the `access_token` value, as you will need to provide it to your script, app, or system.

## (Optional) Step 4: Create an Azure Databricks OAuth token for a Microsoft Entra ID service principal

Important

Databricks doesn't recommend manually creating Azure Databricks OAuth tokens for Microsoft Entra ID managed service principals. They expire within one hour and require manual replacement. Instead, use tools or SDKs that implement [unified authentication](<../unified_auth.md>) to automatically generate and replace tokens using [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

If you need to manually create an Azure Databricks OAuth token for a Microsoft Entra ID service principal, see [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>).
