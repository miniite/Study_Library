---
id: "TOOLS/Databricks/MS_Learn/19_Apps/auth/01_App_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure authorization in a Databricks app - App authorization

[← overview](<_index.md>) · [User authorization →](<02_User_authorization.md>) · section 1/3 of [Configure authorization in a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Databricks Apps uses OAuth 2.0 to authorize access through a service principal (app authorization) or the scopes of the signed-in user (user authorization).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each Azure Databricks app has a dedicated [service principal](<../../25_Administration/service_principals.md>) that acts as its identity when it accesses Azure Databricks resources. This service principal is unique to the app instance and can't be reused across apps. You can't change the service principal assigned to an app or specify an existing service principal during app creation. Azure Databricks uses this identity to evaluate the app's permissions independently of any user, so the app can only access resources explicitly granted to it, even outside the context of user interaction.

This separation enforces security boundaries between apps. It also makes app activity auditable and supports scenarios like background processing or automated tasks.

The service principal is represented by a unique ID. Copy it from the app’s **Authorization** tab:

![View service principal in a Databricks app](<../../_media/app_auth_07d1e9_5d9b58.png>)

When you create an app, Azure Databricks automatically provisions a dedicated service principal for the app. The service principal remains the same across all deployments of the app. When you delete the app, Azure Databricks deletes the service principal.

Use the service principal for actions that the app performs on its own, without requiring the context of an individual user. Common use cases include:

- Running background tasks
- Reading or writing shared configuration or metadata
- Logging activity or usage metrics
- Calling external services through secure endpoints

All actions initiated by the app use the service principal’s permissions. Grant the service principal access to specific resources using standard permission assignments. However, it doesn’t support user-level access control. All users who interact with the app share the same permissions defined for the service principal, which prevents the app from enforcing fine-grained policies based on individual user identity.

The following example shows how an app uses its service principal to query data in Unity Catalog:

![View how a service principal authenticates in an app](<../../_media/service_principal_diagram_18406f_8c7a53.png>)

In this case, the service principal needs explicit access to both the SQL warehouse and the Unity Catalog table it queries.

This model works well when you want all users of the app to see the same data or when the app performs shared operations not tied to user-specific access controls.

### Retrieve app authorization credentials

For app authorization, Azure Databricks automatically injects service principal credentials into the app’s environment. The following environment variables hold the required OAuth client values:

| Variable | Description |
| --- | --- |
| `DATABRICKS_CLIENT_ID` | Service principal OAuth client ID |
| `DATABRICKS_CLIENT_SECRET` | Service principal OAuth client secret |

Azure Databricks sets the environment variables automatically in the app runtime. The app uses these variables when it authenticates as itself.

#### Python

```python
import os

client_id = os.getenv('DATABRICKS_CLIENT_ID')
client_secret = os.getenv('DATABRICKS_CLIENT_SECRET')
```

#### JavaScript

```javascript
const clientId = process.env.DATABRICKS_CLIENT_ID;
const clientSecret = process.env.DATABRICKS_CLIENT_SECRET;
```

Note

If you're using the Databricks SDKs, you typically don’t need to manually access these environment variables. The SDKs follow [unified authentication](<../../23_Developers/unified_auth.md>) and automatically detect credentials in the environment.

#### Example: Query with app authorization

##### Python

This example uses the SDK Config object, which pulls service principal credentials from environment variables and performs OAuth authorization.

```python
from databricks import sql
from databricks.sdk.core import Config

cfg = Config()

conn = sql.connect(
    server_hostname=cfg.host,
    http_path="<your-warehouse-http-path>",
    credentials_provider=lambda: cfg.authenticate,
)

query = "SELECT * FROM main.sandbox.sales_customers LIMIT 1000"

with conn.cursor() as cursor:
    cursor.execute(query)
    df = cursor.fetchall_arrow().to_pandas()
    print(df.head())

conn.close()
```

##### JavaScript

This example uses environment variables to authenticate with a service principal using OAuth and run a query with the [Databricks SQL Driver for Node.js](<../../23_Developers/nodejs_sql_driver/_index.md>).

```javascript
import { DBSQLClient } from '@databricks/sql';

const client = new DBSQLClient();

const connection = await client.connect({
  authType: 'databricks-oauth',
  host: process.env.DATABRICKS_SERVER_HOSTNAME,
  path: process.env.DATABRICKS_HTTP_PATH,
  oauthClientId: process.env.DATABRICKS_CLIENT_ID,
  oauthClientSecret: process.env.DATABRICKS_CLIENT_SECRET,
});

const query = 'SELECT * FROM main.sandbox.sales_customers LIMIT 1000';
const cursor = await connection.cursor(query);

const rows = [];
for await (const row of cursor) {
  rows.push(row);
}

console.log(rows.slice(0, 5)); // Like df.head()

await connection.close();
```
