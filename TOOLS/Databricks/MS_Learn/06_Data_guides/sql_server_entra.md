---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_server_entra"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server-entra"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Microsoft Entra ID for SQL Server federation

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server-entra)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server using Microsoft Entra ID authentication, including both the user-to-machine (U2M) and machine-to-machine (M2M) flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server-entra](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server-entra); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server using Microsoft Entra ID authentication. Both the user-to-machine (U2M) and machine-to-machine (M2M) OAuth flows are supported.

## Supported OAuth flows

- **U2M**: Authenticate using a Microsoft account. The user is prompted to sign in using a redirect URI, and the access token is issued for the user.
- **M2M**: Authenticate using a service principal. The access token is issued for the application instead of for a specific user.

In the Databricks workspace, **OAuth** refers to U2M authentication, and **OAuth Machine to Machine** refers to M2M authentication.

## Requirements

Before you can run federated queries on SQL Server using Entra ID, you must have the following:

- Access to an Azure subscription and permissions to register applications in Microsoft Entra ID.
- Admin access to your SQL Server instance to create Entra principals.

## Register an application in Microsoft Entra ID

To create an application registration for authentication, do the following:

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Navigate to **Microsoft Entra ID** > **App registrations** > **New registration**.
3. Enter a name for your app.
   - For **U2M (OAuth)**, set the redirect URI to the following: `https://<workspace-url>/login/oauth/azure.html`
   - For **M2M (Service Principal)**, leave the redirect URI empty.
4. Click **Register**.
5. Copy the **Application (client) ID** and the **Directory (tenant) ID**.
6. Navigate to **Certificates & secrets** > **New client secret**.
7. Save the generated secret value.

## Assign permissions to the application

To allow the application to authenticate to SQL Server, assign the required API permissions:

1. Navigate to **API permissions** > **Add a permission**.
2. Select **Azure SQL Database** > **user\_impersonation** (Delegated permissions).
3. For M2M, make sure that the app has the required permissions for service principal authentication.
4. For M2M auth on Azure SQL Managed Instance, make sure you have [assigned the managed instance identity to the "Directory Readers" role](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-directory-readers-role-tutorial?view=azuresql).

## Create a service principal in SQL Server (M2M only)

1. Connect to your SQL Server instance using your Entra ID login credentials. You must have permissions to create a new user.
2. Create a new login and user for the Entra app.
3. Grant read permissions to the user.

   ```sql
   CREATE LOGIN [<app_name>] FROM EXTERNAL PROVIDER;
   CREATE USER [<app_name>] FROM LOGIN [<app_name>];
   ALTER ROLE db_datareader ADD MEMBER [<app_name>];
   ```

For details and advanced scenarios, see the following pages in the Microsoft documentation:

- [Create Microsoft Entra principals in SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-configure?view=azuresql&tabs=azure-portal#create-microsoft-entra-principals-in-sql)
- [Overview: Microsoft Entra authentication for Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-overview?view=azuresql)
- [Grant roles and permissions to a database user](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles?view=sql-server-ver17)

## Create a connection

In the Databricks workspace, do the following:

1. In the sidebar, click **Catalog** > **Add** > **Create a connection**.
2. For **Connection type**, select **SQL Server**.
3. For **Auth type**, select **OAuth** (U2M) or **OAuth Machine to Machine** (M2M).
4. Enter the following connection properties:
   - **Host**: SQL Server hostname.
   - **Port**: SQL Server port.
   - **User**: For U2M, your Microsoft account user. For M2M, the service principal name.
   - Enter the **Client ID** and **Client secret** from the Entra app registration.
   - Enter the **Authorization Endpoint**:
     - U2M: `https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/authorize`
     - M2M: `https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token`
   - For **OAuth scope**, enter `https://database.windows.net/.default offline_access` (U2M only).
5. For U2M, click **Sign in with Azure Entra ID** and complete the authentication flow.
6. Click **Create connection** and proceed to catalog creation.

## Next steps

Now that the connection to SQL Server has been created, you can:

- Create a foreign catalog and query your data. See [Run federated queries on Microsoft SQL Server](<sql_server/_index.md>).
- If you want to use Microsoft Entra authentication for SQL Server ingestion, [grant the necessary privileges](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/sql-server-privileges).
