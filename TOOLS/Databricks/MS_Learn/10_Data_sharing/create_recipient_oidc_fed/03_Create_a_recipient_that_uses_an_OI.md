---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_oidc_fed/03_Create_a_recipient_that_uses_an_OI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Open ID Connect (OIDC) federation for OpenSharing recipients - Create a recipient that uses an OIDC federation policy

[← Which Identity Provider to Use?](<02_Which_Identity_Provider_to_Use.md>) · [Share with Iceberg recipient →](<04_Share_with_Iceberg_recipient.md>) · section 3/4 of [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use OIDC federation to enable non-Databricks recipients to authenticate to Azure Databricks to access OpenSharing shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Step 1. Create an Open OIDC Federation Recipient

To create a recipient that authenticates using OIDC:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **New recipient**.
4. Enter the **Recipient name**.
5. For **Recipient type**, select **Open**.
6. Choose OIDC Federation as the Open **Authentication method**.
7. Click **Create**.
8. (Optional) Create custom **Recipient properties**.
   On the recipient **Details** tab, click **Edit properties > +Add property**. Then add a property name (**Key**) and **Value**. For details, see [Manage recipient properties](<../manage_recipients/_index.md>).

### Step 2. Create OIDC Federation Policy

Before creating the policy, gather the necessary information from the recipient about their IdP, including the users, groups, service principals or OAuth applications that should have access to the share. If you're using your own (internal) IdP for internal sharing, retrieve this information from your own identity system.

You must first request information from the recipient about their IdP and the users, groups, service principals or OAuth applications that should have access to the share. You then provide that information in Azure Databricks when you create the recipient.

1. On the recipient edit page, under **OIDC federation policies**, click **Add policy**.

![OIDC policy configuration dialog](<../../_media/oidc_policy_f89fc6_de4db3.png>)

1. Enter the following:

   - **Policy name**: Human-readable name for the policy.
   - **Issuer URL**: The HTTPS URL of the IdP issuing the JWT token.
   - **Subject claim**: The claim in the JWT that identifies the authenticating identity type.
     In Microsoft Entra ID, you can configure the following values:

     - **`oid` (Object ID)**: Select if a user is intended to access the data via a U2M application, such as PowerBI.
     - **`groups`**: Select if a group of users is intended to access the data via a U2M application, such as PowerBI.
     - **`azp`**: Select if an OAuth application is intended to access the data via a M2M application, such as Python OpenSharing Client or Spark OpenSharing Client.

     In some other IdPs, claims such as sub or others may be used. Refer to the IdP documentation to determine the correct claim for your use case.
   - **Subject**: The specific user, group, or application allowed to access the share.
   - **Audiences**: One or more resource identifiers the JWT must match. A token is considered valid if its aud claim matches any of the listed audiences.
2. Click **Save**.

If you're unsure about the values to use (issuer, subject claim, subject, audience), refer to the following example.
You need to determine the details of the OIDC Federation Policy before creating it.

If you are using an external recipient managed IdP request the following information from the recipient shared using a secure channel.
If you are using your internal provider managed IdP, this information is from your own IdP based on the identities that you are sharing with.

#### Example for U2M when IdP is Entra ID:

These are example configuration for sharing with a specific user with Object ID `11111111-2222-3333-4444-555555555555` in Entra ID tenant `aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee`

- Issuer: `https://login.microsoftonline.com/aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee/v2.0`
- subject claim: `oid` (Object ID)
- Subject: `11111111-2222-3333-4444-555555555555`
- Audiences: `64978f70-f6a6-4204-a29e-87d74bfea138` (This is the client ID of the multi-tenant app registered by Databricks in Entra ID)

These are example configuration for sharing with a specific group with Object ID `66666666-2222-3333-4444-555555555555` in Entra ID tenant `aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee`

- Issuer: `https://login.microsoftonline.com/aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee/v2.0`
- subject claim: `groups`
- Subject: `66666666-2222-3333-4444-555555555555`
- Audiences: `64978f70-f6a6-4204-a29e-87d74bfea138` (This is the client ID of the multi-tenant app registered by Databricks in Entra ID)

Note

For U2M applications like Power BI and Tableau, the audience should be the multi-tenant app ID registered by Databricks in Entra ID, which is `64978f70-f6a6-4204-a29e-87d74bfea138`.

For more information about U2M applications and their OIDC Federation policies see [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<../sharing_over_oidc_u2m/_index.md>).

#### Example for M2M when IdP is Entra ID:

For an M2M OAuth application with Application (client) ID `11111111-2222-3333-4444-555555555555` in Entra ID tenant `aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee`:

- Issuer: `https://login.microsoftonline.com/aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee/v2.0`
- Subject claim: `azp`
- subject: `11111111-2222-3333-4444-555555555555` (This is the Application (client) ID, which is the client ID of the registered OAuth application and can be found in the recipient's Entra ID portal)
- Audiences: `66666666-2222-3333-4444-555555555555` (This can be any valid audience identifier defined by the recipient, such as the client ID of the registered OAuth application.)
  For more information about M2M applications and their OIDC Federation policies see [Read data shared using Open ID Connect (OIDC) federation in an M2M flow](<../sharing_over_oidc_m2m.md>).

### Step 3. Grant the recipient access to a share

After you've created the recipient and [created shares](<../create_share/_index.md>), you can grant the recipient access to those shares.

To grant share access to recipients, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `GRANT ON SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: One of the following:

- Metastore admin.
- Delegated permissions or ownership on both the share and the recipient objects ((`USE SHARE` + `SET SHARE PERMISSION`) or share owner) AND (`USE RECIPIENT` or recipient owner).

For instructions, see [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>).
