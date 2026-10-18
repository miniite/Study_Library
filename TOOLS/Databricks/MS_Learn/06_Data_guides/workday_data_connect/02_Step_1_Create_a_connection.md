---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workday_data_connect/02_Step_1_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workday Data Connect catalog federation - Step 1: Create a connection

[← Requirements](<01_Requirements.md>) · [Step 2: Create a foreign catalog →](<03_Step_2_Create_a_foreign_catalog.md>) · section 2/4 of [Workday Data Connect catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use catalog federation to govern Workday Data Connect Iceberg tables in Unity Catalog and query them directly from Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect](https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies the endpoint and credentials that Azure Databricks uses to communicate with the Workday Data Connect catalog.

To create a connection, use Catalog Explorer or the `CREATE CONNECTION` SQL command:

### Catalog Explorer

To create the connection:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) plus icon and select **Create a connection** from the menu.
3. On the **Connection basics** page, enter a **Connection name**.
4. Select a **Connection type** of **Workday Data Connect**.
5. Click **Next**.
6. On the **Connection details** page, enter the following values:
   - **Host**: The hostname of your Workday Data Connect endpoint, for example `mycompany.myworkday.com`.
   - **Tenant**: Your Workday tenant.
   - **Client ID**: Client ID of the Workday API client.
   - **Private key**: An RSA private key in PEM format.
   - **Principal name**: The name of the ISU that you registered as the catalog principal.
   - **Principal role**: The Workday principal role that scopes read access to the shared tables. The default is `ALL`. To scope access down, set a specific role, for example `all-reads-role`.

### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE CONNECTION <connection-name> TYPE WORKDAY_DATA_CONNECT
OPTIONS (
  host '<workday-host>',
  tenant '<workday-tenant>',
  client_id '<client-id>',
  private_key secret('<secret-scope>','<secret-key>'),
  principal_name '<isu-name>',
  principal_role '<principal-role>'
);
```

- `host`: The hostname of your Workday Data Connect endpoint, for example `mycompany.myworkday.com`.
- `tenant`: Your Workday tenant.
- `client_id`: Client ID of the Workday API client.
- `private_key`: An RSA private key in PEM format. Databricks recommends that you store it as a secret.
- `principal_name`: The name of the ISU that you registered as the catalog principal.
- `principal_role`: The Workday principal role that scopes read access to the shared tables. The default is `ALL`. To scope access down, set a specific role, for example `all-reads-role`.

Databricks recommends that you use secrets instead of plaintext strings for sensitive values like the private key. For information about creating secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
