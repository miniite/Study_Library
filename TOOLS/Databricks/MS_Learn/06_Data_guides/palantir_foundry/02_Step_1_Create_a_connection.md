---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/palantir_foundry/02_Step_1_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Palantir Foundry catalog federation - Step 1: Create a connection

[← Requirements](<01_Requirements.md>) · [Step 2: Create a foreign catalog →](<03_Step_2_Create_a_foreign_catalog.md>) · section 2/5 of [Palantir Foundry catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Palantir Foundry catalog federation lets Unity Catalog govern Palantir Foundry Iceberg tables and query them directly from cloud storage on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Permissions required**: Metastore admin or user with the `CREATE CONNECTION` privilege.

A connection specifies a path and credentials for accessing an external system. It identifies the Palantir Foundry host and the credentials to authenticate with, not the folder to federate. You select the [root folder](#root-folder) when you create the foreign catalog in [Step 2: Create a foreign catalog](#step-2-create-a-foreign-catalog).

Palantir Foundry federation supports two authentication methods, described in the following subsections. Both require a Palantir Foundry [third-party application](https://www.palantir.com/docs/foundry/platform-security-third-party/register-3pa).

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

### OAuth User to Machine (U2M)

With OAuth User to Machine (U2M), Unity Catalog accesses Foundry as the user who authenticates the connection. Create this connection using Catalog Explorer. This method can't be set up using SQL, because the OAuth sign-in flow requires the UI.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Palantir Foundry** and an **Auth type** of **OAuth User to Machine**, then click **Next**.
5. On the **Authentication** page, enter the **Host** of your Palantir Foundry instance, for example `your-company.palantirfoundry.com`, and complete the OAuth sign-in flow to authorize the connection.
6. (Optional) Add a comment.
7. Click **Create connection**.

### OAuth Machine to Machine (M2M)

With OAuth Machine to Machine (M2M), Unity Catalog accesses Foundry as the service user behind the third-party application, using the client credentials grant. Create this connection using Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Palantir Foundry** and an **Auth type** of **OAuth Machine to Machine**, then click **Next**.
5. On the **Authentication** page, enter the following:
   - **Host**: The hostname of your Palantir Foundry instance, for example `your-company.palantirfoundry.com`.
   - **Client ID**: The client ID from your Palantir Foundry third-party application.
   - **Client secret**: The client secret from your Palantir Foundry third-party application.
6. (Optional) Add a comment.
7. Click **Create connection**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor. Replace the placeholder values:

- `<connection-name>`: Name for the connection in Azure Databricks.
- `<palantir-host>`: The hostname of your Palantir Foundry instance, for example `your-company.palantirfoundry.com`.
- `<client-id>`: The client ID from your Palantir Foundry third-party application.
- `<secret-scope>` and `<secret-key>`: The secret scope and key that store the client secret from your Palantir Foundry third-party application.

```sql
CREATE CONNECTION <connection-name> TYPE PALANTIR
OPTIONS (
  host '<palantir-host>',
  client_id '<client-id>',
  client_secret secret('<secret-scope>','<secret-key>')
);
```

Databricks recommends that you use [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like the client secret. For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
