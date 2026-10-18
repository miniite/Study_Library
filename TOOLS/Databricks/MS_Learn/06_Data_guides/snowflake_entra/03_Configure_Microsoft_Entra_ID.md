---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_entra/03_Configure_Microsoft_Entra_ID"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Microsoft Entra ID) - Configure Microsoft Entra ID

[← Determine an OAuth flow](<02_Determine_an_OAuth_flow.md>) · [Create a security integration in Snowflake →](<04_Create_a_security_integration_in_S.md>) · section 3/6 of [Run federated queries on Snowflake (Microsoft Entra ID)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The exact Entra configuration depends on the needs and policies of your company. The steps in this and following sections serve as a guide to get you to a functional OAuth setup, and represent a simple, working example, not an exhaustive Entra resource. Refer to Azure documentation for in-depth coverage of their platform and features.

### Configure the OAuth resource application

The resource application represents Snowflake in Microsoft Entra ID and defines the permissions (scopes) that clients can request.

1. Sign in to **Microsoft Azure Portal**.
2. Navigate to **Microsoft Entra ID**, and note **Tenant ID** in the Overview section. We will refer to this value as `<TENANT_ID>` in the future.
3. Expand the **Manage** dropdown, navigate to **App Registrations**, and click **New registration**.
   1. Enter a descriptive name, for example, "Snowflake OAuth Resource".
   2. Select **Accounts in this organizational directory only (Default Directory only - Single tenant)** for the supported account types.
   3. Click **Register**.
4. In the Overview section of the newly created app registration, note **Application (client) ID** value, we will refer to it in the future as `<RESOURCE_APP_ID>`.
5. Navigate to **Expose an API** in the drawer on the left, and click **Add** near Application ID URI at the top. The default value should be of the format `api://<RESOURCE_APP_ID>` and it will function as the OAuth audience claim. You can instead set a value containing your organization's domain, like `https://yourorg.onmicrosoft.com/<RESOURCE_APP_ID>` (see [Restrictions on identifier URIs of Microsoft Entra applications](https://learn.microsoft.com/en-us/entra/identity-platform/identifier-uri-restrictions)). Save the final value, we will refer to it as `<SNOWFLAKE_APPLICATION_ID_URI>` during the security integration setup.
6. (U2M only) In the **Expose an API** section, click **Add a scope**.
   1. Enter the name of your Snowflake role with the `session:role:` prefix as the scope name. For example, `session:role:analyst`.
   2. Select who can consent.
   3. Enter the admin consent display name, e.g. Account Admin.
   4. Enter the admin consent description, e.g. Can administer the Snowflake account.
   5. Finally, click **Add scope**.
7. (M2M only) Navigate to **App roles**, and click **Create app role**.
   1. Display name: enter a name, it can match the role value, in our case, PUBLIC.
   2. Allowed member types: choose Applications.
   3. Value: select the scope, we will use `session:role:PUBLIC`.
   4. Description: enter a description - ideally you should describe the level of access the role provides.
   5. Do you want to enable this app role? Make sure your role is enabled by selecting the checkmark.
   6. Click **Apply**.

### Create an OAuth client application

The client application represents the client (Azure Databricks) which will connect to Snowflake in order to obtain tokens.

1. Navigate to **App Registrations** again and click **New registration**.
   1. Enter a descriptive name, for example, "Snowflake OAuth Client".
   2. For supported account types, select **Accounts in this organizational directory only (Default Directory only - Single tenant)**.
   3. Click **Register**.
2. In the Overview section, copy and save the **Application (client) ID** field. This value will be referred to as `<CLIENT_ID>` in the future when setting up connection in Azure Databricks.
3. (M2M only) Click on the link next to **Managed application in local directory**. There, copy and save the value in the **Object ID** field. In future steps we will refer to this as `<CLIENT_OBJECT_ID>` - it will be required to create a mapping between the client and security integration in Snowflake.
4. Navigate back and expand the **Manage** dropdown. There, navigate to **Certificates & secrets**, then click on **New Client Secret**.
   1. Choose a description, e.g. Azure Databricks Client Secret
   2. Choose secret expiration according to your needs. Once the secret expires, you will need to create a new one in Entra and update the connection in Azure Databricks.
   3. Click **Add** below.
   4. Once added, copy and securely store the value in the Value column - you will not be able to see it again after leaving the page. We will refer to this value as `<CLIENT_SECRET>` when creating a connection in Azure Databricks.
5. Navigate to **API permissions**, and click **Add a permission**.
   1. Go to the **APIs my organization uses** tab.
   2. Search for the resource app you have created in the previous section and click on it.
   3. (U2M only) Click the large **Delegated permissions** button, and select the role you have created in the previous step under Permissions.
   4. (M2M only) Click the large **Application permissions** button, and select the role you have created in the previous step under Permissions.
   5. Click **Add permissions**.
6. Finally, click **Grant Admin consent for Default Directory**.
7. (U2M only) Last step is setting up a redirect URI. When you initiate the Entra login process from Azure Databricks, the redirect URL tells Entra which Azure Databricks page to get back to if the login was successful.
   1. In the **Manage** dropdown, navigate to the **Authentication** section.
   2. Click on **Add a platform** and choose **Web application**.
   3. Enter a redirect URI in the `https://<YOUR_DATABRICKS_WORKSPACE>/login/oauth/snowflake.html` format.
   4. Click **Configure**.
