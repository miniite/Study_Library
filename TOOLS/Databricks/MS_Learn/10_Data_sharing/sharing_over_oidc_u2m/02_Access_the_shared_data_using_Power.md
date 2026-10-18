---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/sharing_over_oidc_u2m/02_Access_the_shared_data_using_Power"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Open ID Connect (OIDC) federation in a U2M flow - Access the shared data using Power BI

[← Overview of the user-to-machine (U2M) authentication flow using OIDC token federation + Get the OIDC policy field values from Entra ID](<01_Overview_of_the_user_to_machine_U2.md>) · [overview ↑](<_index.md>) · section 2/2 of [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to use user-to-machine (U2M) OIDC federation to enable non-Databricks recipients to access Databricks-provided OpenSharing shares
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the provider creates the policy for you, they will share a link to the Databricks OIDC Portal, which can be opened from anywhere and accessed multiple times. This link does not contain any sensitive information.

### Requirements

The Power BI Desktop must be version 2.141.1253.0 (released on March 31, 2025) or later.

### Access the share

1. Go to the OIDC profile portal URL that the Databricks provider shared with you.

   Request the URL if you haven't yet received it.
2. On the portal page, select the **U2M** tile and, under **To use on Power BI**, copy the serving endpoint.
3. In Power BI, go to **Get data** and search for *Delta Sharing*, select **OpenSharing**, and click **Connect**.
4. On the **OpenSharing** dialog, paste the serving endpoint URL in the **OpenSharing Server URL** field and click **OK**.
5. On the **OpenSharing** authentication dialog, make sure that **OAuth** is selected in the sidebar, and click **Sign in**.

   You are taken to your IdP login page. Log in as you usually do.
6. Return to the **OpenSharing** authentication dialog and click **Connect**.
7. In the Navigator, the shared data is listed under the OpenSharing URL.

### Approve of Multi-Tenant App

To be able to use the Databricks published multi-tenant app(DeltaSharing), the Entra ID tenant admin needs to open this URL in their browser and
sign in with admin identity to approve usage: [https://login.microsoftonline.com/{organization}/adminconsent?client\_id=64978f70-f6a6-4204-a29e-87d74bfea138](https://login.microsoftonline.com/%7Borganization%7D/adminconsent?client_id=64978f70-f6a6-4204-a29e-87d74bfea138).
Please replace `{organization}` with your Azure tenant ID. This is a one time action, more info here: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent?pivots=portal>.

## Access the shared data using Tableau

To access the share using Tableau:

1. Go to the OIDC profile portal URL that the Databricks provider shared with you.

   Request the URL if you haven't yet received it.
2. On the portal page, select the **U2M** tile and, under **To use on Tableau**, download the profile file.
3. Find and copy the OpenSharing endpoint.
4. Open the Tableau OpenSharing OAuth connector to authenticate automatically with your IdP and launch the connector page.
5. On the connector page, paste the OpenSharing endpoint URL. The bearer token is prepopulated.

For more information, see the [Tableau OpenSharing connector readme in Databricks Labs](https://github.com/databrickslabs/sandbox/tree/main/tableau-delta-sharing-connector-oauth).
