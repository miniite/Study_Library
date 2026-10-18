---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_okta/04_Create_a_security_integration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Okta) - Create a security integration

[← Configure Okta](<03_Configure_Okta.md>) · [Create a connection →](<05_Create_a_connection.md>) · section 4/6 of [Run federated queries on Snowflake (Okta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to run federated queries on Snowflake data not managed by Azure Databricks using Okta as the external OAuth provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step configures a security integration in Snowflake so that Snowflake can communicate securely with Okta, validate tokens, and provide the appropriate data access based on the role associated with the OAuth access token.

### U2M flow

1. Connect to your Snowflake account as a user with the `ACCOUNTADMIN` role.
2. Run the `CREATE SECURITY INTEGRATION` command. For example:

   ```sql
   CREATE SECURITY INTEGRATION <OKTA_U2M_SECURITY_INTEGRATION_NAME>
   TYPE = EXTERNAL_OAUTH
   ENABLED = TRUE
   EXTERNAL_OAUTH_TYPE = OKTA
   EXTERNAL_OAUTH_ISSUER = '<OKTA_OAUTH_ISSUER_URL>'
   EXTERNAL_OAUTH_JWS_KEYS_URL = '<OKTA_OAUTH_ISSUER_URL>/v1/keys'
   EXTERNAL_OAUTH_AUDIENCE_LIST = ('<SNOWFLAKE_APPLICATION_ID_URI>')
   EXTERNAL_OAUTH_TOKEN_USER_MAPPING_CLAIM = 'sub'
   EXTERNAL_OAUTH_SNOWFLAKE_USER_MAPPING_ATTRIBUTE = 'EMAIL_ADDRESS';
   ```

   The example uses the email mapping claim and attribute. This requires that your Snowflake user email matches the email of the Okta user.

   ```sql
   ALTER USER <SNOWFLAKE_USER> SET EMAIL = '<YOUR_EMAIL>';
   ```

   You can use different claims, depending on your requirements.

### M2M flow

1. Connect to your Snowflake account as a user with the `ACCOUNTADMIN` role.
2. Run the `CREATE SECURITY INTEGRATION` command. For example:

   ```sql
   CREATE OR REPLACE SECURITY INTEGRATION <OKTA_M2M_SECURITY_INTEGRATION_NAME>
   TYPE = EXTERNAL_OAUTH
   ENABLED = TRUE
   EXTERNAL_OAUTH_TYPE = OKTA
   EXTERNAL_OAUTH_ISSUER = '<OKTA_OAUTH_ISSUER_URL>'
   EXTERNAL_OAUTH_JWS_KEYS_URL = '<OKTA_OAUTH_ISSUER_URL>/v1/keys'
   EXTERNAL_OAUTH_AUDIENCE_LIST = ('<SNOWFLAKE_APPLICATION_ID_URI>')
   EXTERNAL_OAUTH_TOKEN_USER_MAPPING_CLAIM = 'sub'
   EXTERNAL_OAUTH_SNOWFLAKE_USER_MAPPING_ATTRIBUTE = 'login_name';
   ```

   You must create a new non-human user in Snowflake to represent the client connecting to the database. Set login name to the Client ID of the OAuth client.

   ```sql
   CREATE OR REPLACE USER <OKTA_M2M_CLIENT_USER>
   LOGIN_NAME = '<CLIENT_ID>'
   DEFAULT_ROLE = 'PUBLIC';
   ```
