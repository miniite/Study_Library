---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/authentication/02_OAuth_token_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# About authentication - OAuth token authentication

[← Overview](<01_Overview.md>) · [Postgres password authentication →](<03_Postgres_password_authentication.md>) · section 2/3 of [About authentication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to authenticate database connections using OAuth tokens or Postgres passwords, including token rotation and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OAuth token authentication allows you to connect using your Azure Databricks identity. You generate a time-limited OAuth token and use it as a password when connecting to Postgres.

The project owner's OAuth role is created automatically. To enable OAuth authentication for other Azure Databricks identities, you must create their Postgres roles using the `databricks_auth` extension and SQL. See [Create an OAuth role for a DB identity using SQL](<../postgres_roles/_index.md>).

### How OAuth tokens work

- **Token lifetime:** OAuth tokens expire after one hour.
- **Expiration enforcement:** Token expiration is enforced only at login. Open connections remain active even after the token expires.
- **Token refresh:** For interactive sessions, generate a new token when needed. For applications with long-running connections, implement [token rotation](#token-rotation) to automatically refresh credentials.

### Requirements and limitations

- **Corresponding Postgres role required**: Your Azure Databricks identity must have a corresponding Postgres role. The project owner's role is created automatically. For other Azure Databricks identities, create their roles using the `databricks_auth` extension.
- **Workspace scoping**: OAuth tokens are workspace-scoped and must belong to the same workspace that owns the project. Cross-workspace token authentication is not supported.
- **SSL required**: Token-based authentication requires SSL connections. All clients must be configured to use SSL (typically `sslmode=require`).
- **Connection pooling not supported**: The built-in PgBouncer connection pooler does not support OAuth authentication. Use native Postgres password roles for pooled connections. See [Use connection pooling](<../connection_pooling.md>).

### Obtain an OAuth token in a user-to-machine flow

If you are a database owner, admin, or your Azure Databricks identity has a corresponding Postgres role for the database, you can obtain an OAuth token from the UI, the Databricks API, CLI, or one of the Databricks SDKs.

For other Azure Databricks identity users, see [Authorize user access to Azure Databricks with OAuth](<../../23_Developers/oauth_u2m/_index.md>) for the workspace-level authorization instructions to obtain OAuth tokens.

#### UI

When using SQL clients like psql or DBeaver, use the Lakebase UI to generate tokens:

1. Navigate to your project in the Lakebase App.
2. Select the branch and compute you want to connect to.
3. Click **Connect** and follow the instructions to generate an OAuth token.

See [Connect with an OAuth role](<../connect_overview.md#connect-oauth>) for complete instructions.

#### CLI

```bash
# Generate OAuth token for database connection (1-hour expiration)
databricks postgres generate-database-credential projects/my-project/branches/production/endpoints/my-compute --output json
```

**Response:**

```json
{
  "token": "eyJraWQiOiI1NDdkNjFjNzQ2YTk3M2Q3M2ViNjM2YWRiMWY2Nz...",
  "expire_time": "2026-01-22T17:07:00Z"
}
```

Use the `token` value as the password when connecting to your database.

#### Python SDK

You can generate an OAuth token using the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# Generate OAuth token for database connection (1-hour expiration)
credential = w.postgres.generate_database_credential(
    endpoint="projects/my-project/branches/production/endpoints/my-compute"
)

print(f"Token: {credential.token}")
print(f"Expires: {credential.expire_time}")

# Use the token to connect to Postgres
import psycopg

conn = psycopg.connect(
    host="ep-example.database.region.databricks.com",
    port=5432,
    dbname="databricks_postgres",
    user="your.email@company.com",
    password=credential.token,
    sslmode="require"
)
```

#### Java SDK

You can generate an OAuth token using the [Databricks SDK for Java](<../../23_Developers/sdk_java/_index.md>).

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

// Generate OAuth token for database connection (1-hour expiration)
DatabaseCredential credential = w.postgres().generateDatabaseCredential(
    new GenerateDatabaseCredentialRequest()
        .setEndpoint("projects/my-project/branches/production/endpoints/my-compute")
);

System.out.println("Token: " + credential.getToken());
System.out.println("Expires: " + credential.getExpireTime());
```

### Obtain an OAuth token in a machine-to-machine flow

To enable secure, automated (machine-to-machine) access to the database, you must obtain an OAuth token using a Azure Databricks service principal. This process involves configuring the service principal, generating credentials, and minting OAuth tokens for authentication.

1. Configure a service principal with indefinitely lived credentials. For instructions, see [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).
2. Mint new OAuth tokens as the service principal.

#### CLI

```bash
# Generate OAuth token for database connection (1-hour expiration)
databricks postgres generate-database-credential projects/my-project/branches/production/endpoints/my-compute --output json
```

**Response:**

```json
{
  "token": "eyJraWQiOiI1NDdkNjFjNzQ2YTk3M2Q3M2ViNjM2YWRiMWY2Nz...",
  "expire_time": "2026-01-22T17:07:00Z"
}
```

Use the `token` value as the password when connecting to your database.

#### Python SDK

You can generate an OAuth token using the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient(
    host="https://<YOUR WORKSPACE URL>/",
    client_id="<YOUR SERVICE PRINCIPAL ID>",
    client_secret="REDACTED"
)

# Generate OAuth token for database connection (1-hour expiration)
credential = w.postgres.generate_database_credential(
    endpoint="projects/my-project/branches/production/endpoints/my-compute"
)

print(f"Token: {credential.token}")
print(f"Expires: {credential.expire_time}")
```

#### Java SDK

You can generate an OAuth token using the [Databricks SDK for Java](<../../23_Developers/sdk_java/_index.md>).

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.core.DatabricksConfig;
import com.databricks.sdk.service.postgres.*;

// Initialize with service principal credentials
DatabricksConfig config = new DatabricksConfig()
    .setHost("https://<YOUR WORKSPACE URL>/")
    .setClientId("<YOUR SERVICE PRINCIPAL ID>")
    .setClientSecret("REDACTED");

WorkspaceClient w = new WorkspaceClient(config);

// Generate OAuth token for database connection (1-hour expiration)
DatabaseCredential credential = w.postgres().generateDatabaseCredential(
    new GenerateDatabaseCredentialRequest()
        .setEndpoint("projects/my-project/branches/production/endpoints/my-compute")
);

System.out.println("Token: " + credential.getToken());
System.out.println("Expires: " + credential.getExpireTime());
```

Note

Rotate OAuth tokens before hourly expiration:

- Check the expiration time of the OAuth token on each use and refresh when needed.
- Alternatively, set up a background thread to refresh the current OAuth token periodically.

### Token rotation examples

Because OAuth tokens expire after one hour, applications that maintain long-running database connections must implement token rotation to refresh credentials periodically. The following examples demonstrate how to automatically rotate tokens in your application code.

Note

**Requirements for these examples:**

- You must be authenticated to the workspace that owns the project. The `WorkspaceClient()` uses your workspace OAuth credentials to generate database tokens.
- Your Azure Databricks identity must be a member of the workspace where the project was created.
- Get your connection parameters (host, database, endpoint) from the **Connect** dialog in the Lakebase App. See [Quickstart](<../connect_overview.md>) for details.
- The `endpoint` parameter uses the format: `projects/{project-id}/branches/{branch-id}/endpoints/{endpoint-id}`

For workspace authentication setup, see [Authorize user access to Azure Databricks with OAuth](<../../23_Developers/oauth_u2m/_index.md>) or [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

#### Python: psycopg3

This example uses psycopg3's connection pool with a custom connection class that generates a fresh OAuth token every time a new connection is created. This approach ensures each connection from the pool always has a valid, current token.

```python
%pip install "psycopg[binary,pool]"
```

```python
from databricks.sdk import WorkspaceClient

import psycopg
from psycopg_pool import ConnectionPool

w = WorkspaceClient()

class CustomConnection(psycopg.Connection):
    @classmethod
    def connect(cls, conninfo='', **kwargs):
        # Generate a fresh OAuth token for each new connection
        endpoint = "projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>"
        credential = w.postgres.generate_database_credential(endpoint=endpoint)
        kwargs['password'] = credential.token
        return super().connect(conninfo, **kwargs)

# Configure connection parameters (get these from the Connect dialog in the Lakebase App)
username = "your.email@company.com"  # Your DB identity
host = "ep-example.database.region.databricks.com"  # Your compute endpoint hostname
port = 5432
database = "databricks_postgres"

# Create connection pool with custom connection class
pool = ConnectionPool(
    conninfo=f"dbname={database} user={username} host={host} sslmode=require",
    connection_class=CustomConnection,
    min_size=1,
    max_size=10,
    open=True
)

# Use the connection pool
with pool.connection() as conn:
    with conn.cursor() as cursor:
        cursor.execute("SELECT version()")
        for record in cursor:
            print(record)
```

#### Python: SQLAlchemy

This example uses SQLAlchemy's connection pool with an event listener that automatically refreshes the OAuth token before it expires. The event listener fires before each new physical connection is created from the pool and refreshes the token if it is within 2 minutes of expiry, ensuring your application always has a valid token without manual intervention.

```python
%pip install sqlalchemy==2.0.36 "psycopg[binary]==3.2.3" databricks-sdk==0.79.0
```

```python
from databricks.sdk import WorkspaceClient
import time

from sqlalchemy import create_engine, text, event

w = WorkspaceClient()

# Configure connection parameters (get these from the Connect dialog in the Lakebase App)
endpoint = "projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>"
username = "your.email@company.com"  # Your DB identity
host = "ep-example.database.region.databricks.com"  # Your compute endpoint hostname
port = 5432
database = "databricks_postgres"

# Create SQLAlchemy engine
connection_pool = create_engine(f"postgresql+psycopg://{username}:@{host}:{port}/{database}?sslmode=require")

# Global variables for token management
postgres_password = None
token_expiry = 0.0  # Unix timestamp when the current token expires

@event.listens_for(connection_pool, "do_connect")
def provide_token(dialect, conn_rec, cargs, cparams):
    global postgres_password, token_expiry

    # Refresh token if None or expiring within 2 minutes
    if postgres_password is None or time.time() >= token_expiry - 120:
        print("Refreshing PostgreSQL OAuth token")
        credential = w.postgres.generate_database_credential(endpoint=endpoint)
        postgres_password = credential.token
        token_expiry = credential.expire_time.seconds

    cparams["password"] = postgres_password

# Use the connection pool
with connection_pool.connect() as conn:
    result = conn.execute(text("SELECT version()"))
    for row in result:
        print(f"Connected to PostgreSQL database. Version: {row}")
```
