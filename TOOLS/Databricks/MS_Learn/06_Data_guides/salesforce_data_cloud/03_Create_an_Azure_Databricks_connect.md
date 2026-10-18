---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/salesforce_data_cloud/03_Create_an_Azure_Databricks_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Salesforce Data 360 - Create an Azure Databricks connection

[← Create a Salesforce connected app](<02_Create_a_Salesforce_connected_app.md>) · [Create a foreign catalog →](<04_Create_a_foreign_catalog.md>) · section 3/5 of [Run federated queries on Salesforce Data 360](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Salesforce Data 360 data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud](https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Salesforce Data 360**.
5. (Optional) Add a comment.
6. On the **Authentication** page, enter the following connection properties for your Salesforce Data 360:
   - (Optional) Select **Is sandbox**.
   - **Client ID**: Salesforce connected app consumer key.
   - **Client secret**: Salesforce connected app consumer secret.
   - **Client scope**: `cdp_api api cdp_query_api refresh_token offline_access`
7. Click **Sign in with Salesforce**.
8. (OAuth) You are prompted to sign in to Salesforce Data 360 using your SSO credentials.
9. Upon successful login you are directed back to the Databricks **Set up connection** wizard. The **Sign in with Salesforce** button has been replaced with a `Successfully authorized` message.
10. Click **Create connection**.
11. On the **Catalog basics** page, enter a name for the foreign catalog. A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog.
12. Enter the Salesforce data space.
13. (Optional) Click **Test connection** to confirm that it works.
14. Click **Create catalog**.
15. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
16. Change the **Owner** who will be able to manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
17. Grant **Privileges** on the catalog. Click **Grant**:
    1. Specify the **Principals** who will have access to objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
18. Click **Next**.
19. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
20. (Optional) Add a comment.
21. Click **Save**.

### SQL

Databricks recommends using Catalog Explorer to create the connection and the foreign catalog because it requires fewer manual steps than other methods.

If you plan to use SQL to create the Azure Databricks connection and the foreign catalog, your Salesforce Connected App needs to support the redirect URI `https://login.salesforce.com/services/oauth2/success`. This isn't needed if you use Catalog Explorer.

1. Generate PKCE code verifier and code challenge codes. You can do this using an online tool such as <https://tonyxu-io.github.io/pkce-generator/> or by running the following Python script:

   ```python
   %python

   import base64
   import re
   import os
   import hashlib

   code_verifier = base64.urlsafe_b64encode(os.urandom(40)).decode('utf-8')
   code_verifier = re.sub('[^a-zA-Z0-9]+', '', code_verifier)

   code_challenge = hashlib.sha256(code_verifier.encode('utf-8')).digest()
   code_challenge = base64.urlsafe_b64encode(code_challenge).decode('utf-8')
   code_challenge = code_challenge.replace('=', '')
   print(f"pkce_verifier  = \"{code_verifier}\"")
   print(f"code_challenge = \"{code_challenge}\"")
   ```
2. Visit the following URL and authenticate with your Salesforce credentials to get the `authorization_code` (replace `<client_id>` and `<code_challenge>` with your parameters).

   ```
   https://login.salesforce.com/services/oauth2/authorize
   ?client_id=<client_id>
   &redirect_uri=https://login.salesforce.com/services/oauth2/success
   &response_type=code
   &code_challenge=<code_challenge>
   ```

   A URL-encoded authorization code is visible in the redirected URL.
3. Run the following in a notebook or the Databricks SQL query editor:

   ```sql
   CREATE CONNECTION '<Connection name>' TYPE salesforce_data_cloud
   OPTIONS (
     client_id '<Consumer key from Salesforce Connected App>',
     client_secret '<Consumer secret from Salesforce Connected App>',
     pkce_verifier '<pkce_verifier from the last step>',
     authorization_code '<URL decoded `authorization_code`, should end with == instead of %3D%3D>',
     oauth_redirect_uri "https://login.salesforce.com/services/oauth2/success",
     oauth_scope "cdp_api api cdp_query_api refresh_token offline access",
     is_sandbox "false"
     );
   ```

   Databricks recommends that you use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

   ```sql
   CREATE CONNECTION '<Connection name>' TYPE salesforce_data_cloud
   OPTIONS (
     client_id secret ('<Secret scope>','<Secret key client id>'),
     client_secret secret ('<Secret scope>','<Secret key client secret>'),
     pkce_verifier '<pkce_verifier from the last step>',
     authorization_code '<URL decoded `authorization_code`, should end with == instead of %3D%3D>',
     oauth_redirect_uri "https://login.salesforce.com/services/oauth2/success",
     oauth_scope "cdp_api api cdp_query_api refresh_token offline access",
     is_sandbox "false"
     );
   ```

   For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
