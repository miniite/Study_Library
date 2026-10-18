---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_entra/04_Create_a_security_integration_in_S"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Microsoft Entra ID) - Create a security integration in Snowflake

[← Configure Microsoft Entra ID](<03_Configure_Microsoft_Entra_ID.md>) · [Create a connection →](<05_Create_a_connection.md>) · section 4/6 of [Run federated queries on Snowflake (Microsoft Entra ID)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step configures a security integration in Snowflake so that it can communicate securely with Entra ID, validate Entra ID tokens, and provide the appropriate data access based on the role associated with the OAuth access token.

### User-to-Machine flow

1. Connect to your Snowflake account as a user with the `ACCOUNTADMIN` role.
2. Run the `CREATE SECURITY INTEGRATION` command. For example:

   ```sql
   CREATE SECURITY INTEGRATION <ENTRA_U2M_SECURITY_INTEGRATION_NAME>
   TYPE = EXTERNAL_OAUTH
   ENABLED = TRUE
   EXTERNAL_OAUTH_TYPE = AZURE
   EXTERNAL_OAUTH_ISSUER = 'https://sts.windows.net/<TENANT_ID>/'
   EXTERNAL_OAUTH_JWS_KEYS_URL = 'https://login.microsoftonline.com/<TENANT_ID>/discovery/v2.0/keys'
   EXTERNAL_OAUTH_AUDIENCE_LIST = ('<SNOWFLAKE_APPLICATION_ID_URI>')
   EXTERNAL_OAUTH_TOKEN_USER_MAPPING_CLAIM = 'email'
   EXTERNAL_OAUTH_SNOWFLAKE_USER_MAPPING_ATTRIBUTE = 'EMAIL_ADDRESS';
   ```

   The example uses the **email** mapping claim and attribute. This requires that your Snowflake user email matches the email in the Azure tenant.

   ```sql
   ALTER USER <SNOWFLAKE_USER> SET EMAIL = '<YOUR_EMAIL>';
   ```

   It is possible to use different claims, depending on your needs.

### Machine-to-Machine flow

1. Connect to your Snowflake account as a user with the `ACCOUNTADMIN` role.
2. Run the `CREATE SECURITY INTEGRATION` command. For example:

   ```sql
   CREATE OR REPLACE SECURITY INTEGRATION <ENTRA_M2M_SECURITY_INTEGRATION_NAME>
   TYPE = EXTERNAL_OAUTH
   ENABLED = TRUE
   EXTERNAL_OAUTH_TYPE = AZURE
   EXTERNAL_OAUTH_ISSUER = 'https://sts.windows.net/<TENANT_ID>/'
   EXTERNAL_OAUTH_JWS_KEYS_URL = 'https://login.microsoftonline.com/<TENANT_ID>/discovery/v2.0/keys'
   EXTERNAL_OAUTH_AUDIENCE_LIST = ('<SNOWFLAKE_APPLICATION_ID_URI>')
   EXTERNAL_OAUTH_TOKEN_USER_MAPPING_CLAIM = 'sub'
   EXTERNAL_OAUTH_SNOWFLAKE_USER_MAPPING_ATTRIBUTE = 'login_name';
   ```

   You will need to create a new non-human user in Snowflake to represent the client connecting to the database. This step is required for Snowflake to be able to verify and map a user to the Client App representing Azure Databricks in Azure Entra ID.

   ```sql
   CREATE OR REPLACE USER <ENTRA_M2M_CLIENT_USER>
   LOGIN_NAME = '<CLIENT_OBJECT_ID>'
   DEFAULT_ROLE = 'PUBLIC';
   ```
