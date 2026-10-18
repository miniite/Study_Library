---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_okta/03_Configure_Okta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Okta) - Configure Okta

[← Determine an OAuth flow](<02_Determine_an_OAuth_flow.md>) · [Create a security integration →](<04_Create_a_security_integration.md>) · section 3/6 of [Run federated queries on Snowflake (Okta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to run federated queries on Snowflake data not managed by Azure Databricks using Okta as the external OAuth provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The exact Okta configuration depends on the needs and policies of your company. The steps in this and following sections serve as a guide to get you to a functional OAuth setup, and represent a simple, working example, not an exhaustive Okta resource. Refer to Okta documentation for in-depth coverage of their platform and features.

### Create an OAuth client

The OAuth-compatible client in Okta represents an application that needs to interact with Okta's authorization server to obtain tokens. In our case, the client represents Azure Databricks.

1. In the Okta admin console, navigate to **Applications**, then click **Create App Integration**.
2. Choose the **OIDC (OpenID Connect)** sign-in method.
3. Select the application type:

   - (U2M only) Choose **Native Application**.
   - (M2M only) Choose **Web Application**.
4. Click **Next**.
5. Enter a name for the application.
6. Select the grant type:

   - (U2M only) Choose **Authorization Code** and **Refresh Token**.
   - (M2M only) Choose **Client Credentials**.
7. (U2M only) Add `https://<WORKSPACE>/login/oauth/snowflake.html` as the **sign-in redirect URI**.
8. Choose a desired value for controlled access. For testing purposes, **Allow everyone in your organization to access** is sufficient.
9. Keep **immediate access with Federation Broker Mode** enabled.
10. Click **Save**.

    You are redirected to the newly created application page.
11. In the **Client Credentials** section, make a note of the **Client ID** value.
12. Click **Edit** and select **Client secret**, then click **Save**.
13. Copy the secret and store this value for later.

If you opt to disable immediate access with Federation Broker Mode, you must assign a user in the assignment tab. For more information, see the Okta documentation.

### Create an authorization server

1. In the Okta admin console, expand the **Security** section and click **API**.
2. Click **Add Authorization Server**.
3. Enter a name.
4. For the audience, use your Snowflake JDBC URL and host, keeping the URL schema (the `https` prefix).
5. Click **Save**. You will be redirected to the newly created authorization server.
6. In the **Scopes** tab, click **Add Scope**. Set the name to your desired Snowflake scope (for example, `session:role:PUBLIC`). Click **Create**.
7. Click **Access Policies**, then click **Add New Access Policy**.
8. Enter a name and a description for the policy.
9. Assign the policy to the client that you created, then click **Create**.
10. In the access policy, click **Add rule**.
11. Enter a rule name.
12. Select the authorized grant types:

    - (U2M only) Choose **Authorization Code**.
    - (M2M only) Choose **Client Credentials**.
13. For scopes, you can select **Any scopes** or choose the desired scope created earlier.
14. (U2M only) If you want to receive refresh tokens, include `offline_access` in the list of scopes.
15. Configure any additional settings as needed.
16. Finally, click **Create Rule**.

## Retrieve Okta information

Make a note of the following information:

- Client ID and client secret: Retrieve these from the client application you created.
- OIDC (OpenID Connect) metadata:
  1. On the authorization server page, click the **Metadata URI** link in the **Settings** tab.
  2. (U2M only) Copy the **authorization\_endpoint** value in the following format: `https://<OKTA_ENV_ID>.okta.com/oauth2/<AUTH_SERVER_ID>/v1/authorize`
  3. (M2M only) Copy the **Metadata URI** link. Snowflake M2M connections in Databricks read this metadata directly and automatically retrieve all necessary information.
  4. Copy the **issuer** value - this will be needed during Snowflake setup.
