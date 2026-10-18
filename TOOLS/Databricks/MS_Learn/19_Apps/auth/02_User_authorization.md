---
id: "TOOLS/Databricks/MS_Learn/19_Apps/auth/02_User_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure authorization in a Databricks app - User authorization

[← App authorization](<01_App_authorization.md>) · [Authentication methods →](<03_Authentication_methods.md>) · section 2/3 of [Configure authorization in a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Databricks Apps uses OAuth 2.0 to authorize access through a service principal (app authorization) or the scopes of the signed-in user (user authorization).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

User authorization, sometimes referred to as *on-behalf-of-user authorization*, allows a Databricks Apps app to act with the identity of the app user. Azure Databricks forwards the user’s access token to the app, which uses the token to access resources on the user's behalf. Azure Databricks enforces all permissions based on the user’s existing [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) policies.

To manage the security risks of apps acting on a user's behalf, Azure Databricks uses scopes to limit what actions an app can perform through user authorization.

Apply user authorization when the app needs to respect individual user permissions. Typical use cases include:

- Querying tables or volumes
- Accessing SQL warehouses or compute
- Running jobs or workflows tied to user actions

All actions use the existing Unity Catalog permissions of the user:

![View how a user authenticates in an app](<../../_media/user_auth_diagram_d21a6d_d2568d.png>)

User authorization enables fine-grained access control by applying Unity Catalog features like row-level filters and column masks to app activity. This approach keeps access control consistent with workspace governance and avoids hardcoding permission logic into the app.

Note

The forwarded user token is scoped to the workspace where the app runs. You can't use it to query a SQL warehouse or access other resources in a different workspace. To connect to a warehouse that runs in another workspace, use one of the following approaches:

- **Deploy the app in the workspace that hosts the warehouse.** This is the simplest option, and it preserves per-user permission enforcement because the forwarded user token is valid in that workspace.
- **Use a service principal to authenticate to the target workspace.** If you don't require per-user permission enforcement, use [M2M OAuth](<../../23_Developers/oauth_m2m/_index.md>) with a service principal that has access to the warehouse in that workspace, instead of the forwarded user token. All users of the app then share the service principal's permissions.

### Fine-grained permissions with user authorization

When you add user authorization to an app, it enforces the user's existing Unity Catalog permissions, including:

- Row-level filters to restrict visible rows
- Column masks to redact or transform sensitive data

Because Azure Databricks evaluates user authorization requests with the user’s identity, these policies apply automatically when the app accesses data. For example, if a table includes a row filter that limits visibility by region, the app only returns the rows that the user is allowed to query. No additional filtering logic is needed in the app.

This approach avoids duplicating access control logic in application code and ensures consistency with workspace-level governance. When admins update Unity Catalog policies, the app automatically respects those changes.

### Scope-based security and privilege escalation

Apps that use user authorization must declare specific authorization scopes to limit what the app can do on the user's behalf. Scopes restrict access to specific APIs or resource types, such as:

- `sql` for querying SQL warehouses
- `genie` for managing your Genie Agent
- `files` for managing your files and directories

If you don't select any scopes, Azure Databricks assigns a default set that allows the app to retrieve basic user identity information:

- `iam.access-control:read`
- `iam.current-user:read`

These defaults are required to support user authorization functionality, but they don’t permit access to data or compute resources. Add additional scopes when you create or edit the app.

Scopes enforce the principle of least privilege. Make sure to configure the app to request only the scopes that it needs. Azure Databricks blocks access to any functionality outside the approved scopes, even if the user has permission. For example, if the app requests only the `sql` scope, it can't access model serving endpoints, even if the user could outside the app.

When a user first accesses an app, Azure Databricks prompts them to grant the app permission to act within each requested scope. Users consent one time per app and set of scopes. Users can view or revoke the consent they granted. See [Manage your OAuth consent](<../../23_Developers/oauth_u2m/_index.md>).

### Add scopes to an app

Add authorization scopes in the Azure Databricks UI or with the Databricks CLI.

#### UI

Configure user authorization when you create or edit an app in the Azure Databricks UI.

Under **User authorization**, click **+Add scope** and select the scopes that define which Azure Databricks APIs or resources the app can access on behalf of the user. Azure Databricks enforces these scopes at runtime and requires user consent before granting access.

![Add user authorization scopes to a Databricks app](<../../_media/add_scopes_839286_0561cd.png>)

#### CLI

Pass `user_api_scopes` when creating or updating an app:

```bash
databricks apps create <app-name> \
  --json '{
    "user_api_scopes": ["sql", "files"]
  }'
```

```bash
databricks apps create-update <app-name> \
  --json '{
    "update_mask": "user_api_scopes",
    "app": {
      "user_api_scopes": ["sql", "files"]
    }
  }'
```

For a complete example, see the [Databricks Apps authorization demo on GitHub](https://github.com/databricks-solutions/databricks-apps-examples/tree/main/auth-demo). The example app shows how to use both app and user authorization models, and includes setup instructions and example queries with user authorization.

### Supported scopes

Azure Databricks Apps supports the following Azure Databricks API scopes:

- [`ai-functions`](https://docs.databricks.com/api/workspace/api/scopes#ai-functions)
- [`ai-gateway`](https://docs.databricks.com/api/workspace/api/scopes#ai-gateway)
- [`apps`](https://docs.databricks.com/api/workspace/api/scopes#apps)
- [`files`](https://docs.databricks.com/api/workspace/api/scopes#files)
- [`genie`](https://docs.databricks.com/api/workspace/api/scopes#genie)
- [`model-serving`](https://docs.databricks.com/api/workspace/api/scopes#model-serving)
- [`postgres`](https://docs.databricks.com/api/workspace/api/scopes#postgres)
- [`sql`](https://docs.databricks.com/api/workspace/api/scopes#sql)
- [`vector-search`](https://docs.databricks.com/api/workspace/api/scopes#vector-search)
- `sql:restricted-query` (execute read-only SQL queries)

Azure Databricks Apps also supports the following [SDK](https://databricks-sdk-py.readthedocs.io/en/latest/) scopes. These scopes can use the `:read` modifier to restrict access to GET endpoints.

- [`catalog.catalogs`](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/catalog/catalogs.html)
- [`catalog.connections`](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/catalog/connections.html)
- [`catalog.schemas`](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/catalog/schemas.html)
- [`catalog.tables`](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/catalog/tables.html)
- [`workspace.workspace`](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/workspace/workspace.html)

The following scopes are deprecated. Use the current scope instead.

| Deprecated scope | Current scope |
| --- | --- |
| `dashboards.genie` | `genie` |
| `files.files` | `files` |
| `serving.serving-endpoints` | `model-serving` |
| `serving.serving-endpoints-data-plane` | `model-serving` |
| `sql.alerts` | `sql` |
| `sql.alerts-legacy` | `sql` |
| `sql.dashboards` | `sql` |
| `sql.data-sources` | `sql` |
| `sql.dbsql-permissions` | `sql` |
| `sql.queries` | `sql` |
| `sql.queries-legacy` | `sql` |
| `sql.query-history` | `sql` |
| `sql.statement-execution` | `sql` |
| `sql.warehouses` | `sql` |
| `vectorsearch.vector-search-endpoints` | `vector-search` |
| `vectorsearch.vector-search-indexes` | `vector-search` |

### Restrict user authorization scopes

Workspace admins can control which OAuth scopes app developers are allowed to add to apps in the workspace.

#### UI

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click **Development**.
3. Under **Apps**, find the **Restrict OAuth scopes for apps to selected values** setting and configure the allowlist.
4. Refresh the page for the change to take effect.

The default value is **All APIs**, which allows all [supported scopes](#supported-scopes). Selecting **None** disables user authorization.

#### CLI

Use the Databricks CLI to get or update the scope allowlist.

To get the current setting:

```bash
databricks workspace-settings-v2 get-public-workspace-setting allowedAppsUserApiScopes
```

To set specific allowed scopes:

```bash
databricks workspace-settings-v2 patch-public-workspace-setting allowedAppsUserApiScopes \
  --json '{
    "allowed_apps_user_api_scopes": {
      "allowed_scopes": ["sql", "files"]
    },
    "name": "allowedAppsUserApiScopes"
  }'
```

To allow all scopes (default):

```bash
databricks workspace-settings-v2 patch-public-workspace-setting allowedAppsUserApiScopes \
  --json '{
    "allowed_apps_user_api_scopes": {
      "allowed_scopes": ["*"]
    },
    "name": "allowedAppsUserApiScopes"
  }'
```

To disable user authorization, set `allowed_scopes` to an empty array (`[]`).

Account admins can add scopes to apps even if those scopes aren't in the workspace allowlist.

Note

Apps that are already running continue to run with their existing scopes. You can't start, deploy, or update an app until you remove the non-allowed scopes.

### Retrieve user authorization credentials

For user authorization, Azure Databricks forwards the user’s identity and access token to the app in [HTTP headers](<../http_headers.md>). The app must extract these headers to act on the user’s behalf.

How you retrieve these headers depends on the framework you use.

#### Streamlit

```python
import streamlit as st
user_access_token = st.context.headers.get('x-forwarded-access-token')
```

#### Gradio

```python
import gradio as gr

def query_fn(message, history, request: gr.Request):
    access_token = request.headers.get("x-forwarded-access-token")
    ...
```

Gradio automatically injects the request object into your app’s function if you declare it as a parameter. You don't have to construct or fetch the request manually.

#### Dash and Flask

```python
from flask import request

headers = request.headers
user_token = headers.get('x-forwarded-access-token')
```

#### Shiny

```python
user_token = session.http_conn.headers.get('x-forwarded-access-token')
```

#### Express

```javascript
import express from 'express';

const userAccessToken = req.header('x-forwarded-access-token');
```

#### Example: Query with user authorization

In this case, the app passes the user’s access token directly to the connector, and Azure Databricks applies the user’s permissions to the query.

##### Python

```python
from databricks import sql
from databricks.sdk.core import Config
from flask import request

cfg = Config()
user_token = request.headers.get("x-forwarded-access-token")

conn = sql.connect(
    server_hostname=cfg.host,
    http_path="<your-warehouse-http-path>",
    access_token=user_token
)

query = "SELECT * FROM main.sandbox.sales_customers LIMIT 1000"

with conn.cursor() as cursor:
    cursor.execute(query)
    df = cursor.fetchall_arrow().to_pandas()
    print(df.head())

conn.close()
```

##### JavaScript

```javascript
import { DBSQLClient } from '@databricks/sql';
import express from 'express';

const app = express();

app.get('/', async (req, res) => {
  const userToken = req.header('x-forwarded-access-token');

  const client = new DBSQLClient();
  const connection = await client.connect({
    authType: 'access-token',
    host: process.env.DATABRICKS_SERVER_HOSTNAME,
    path: process.env.DATABRICKS_HTTP_PATH,
    token: userToken,
  });

  const query = 'SELECT * FROM main.sandbox.sales_customers LIMIT 1000';
  const cursor = await connection.cursor(query);

  const rows = [];
  for await (const row of cursor) {
    rows.push(row);
  }

  console.log(rows.slice(0, 5));
  await connection.close();

  res.send('Query complete');
});

app.listen(3000);
```

### Best practices for user authorization

When you build apps that perform actions on behalf of users, follow these best practices to ensure secure and auditable access:

- Store app code in folders accessible only to the app owner or a small set of trusted users.
- Grant `CAN MANAGE` permissions only to trusted senior developers who are responsible for app maintenance and review. Grant `CAN USE` permissions only to specific users or groups who are approved to run the app.
- Don't print, log, or write tokens to files. This applies to all logging statements, debugging tools, and error handlers. For example, instead of `print(f"User token: {token}")` use `headers = {"Authorization": f"Bearer {token}"}`.
- Configure each app to request only the minimum required authorization scopes needed for its functionality.
- During code review, verify that scope and permission settings align with security requirements and don't grant unnecessary access.
- Enforce peer review for all app code before deploying to production environments.
- Record structured audit logs for every action your app performs on behalf of users, including the user identity, action type, target resource, and status.
