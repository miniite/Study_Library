---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/tutorial_databricks_apps_autoscaling/04_Step_3_Build_and_configure_your_ap"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect a custom Databricks app to Lakebase - Step 3: Build and configure your application

[← Step 2: Configure database authentication and schema](<03_Step_2_Configure_database_authenti.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect a custom Databricks app to Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to connect a Databricks app to Lakebase using service principal authentication with automatic OAuth token rotation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Download your app files, configure the database connection with automatic OAuth token rotation, and test locally before deploying.

### Download and configure app files

Download your app files from the workspace by copying the export command from the app's **Sync the files** section:

```bash
databricks workspace export-dir /Workspace/Users/<your-email>/databricks_apps/<app-folder>/flask-hello-world-app .
```

Edit `app.yaml` to add database connection details. Get your connection values from the Lakebase **Connect** modal by selecting **Parameters only**:

```yaml
command: ['flask', '--app', 'app.py', 'run', '--host', '0.0.0.0', '--port', '8000']

env:
  - name: PGHOST
    value: '<your-endpoint-hostname>'
  - name: PGDATABASE
    value: 'databricks_postgres'
  - name: PGUSER
    value: '<DATABRICKS_CLIENT_ID>'
  - name: PGPORT
    value: '5432'
  - name: PGSSLMODE
    value: 'require'
  - name: ENDPOINT_NAME
    value: 'projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>'
```

Replace the placeholders:

- `<your-endpoint-hostname>`: Copy the PGHOST value from the Connect modal (for example, `ep-xyz.database.us-west-2.dev.databricks.com`)
- `<DATABRICKS_CLIENT_ID>`: Use your `DATABRICKS_CLIENT_ID` from Step 1
- `projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>`: In the Lakebase app, go to your branch's **Computes** tab, click **Get ID** for your compute, and select **Copy resource name**.

### Implement OAuth token rotation and database query

Replace `app.py` with this code, which adds automatic OAuth token rotation and a database query that fetches the notes from Step 2:

```python
import os
from databricks.sdk import WorkspaceClient
import psycopg
from psycopg_pool import ConnectionPool
from flask import Flask

app = Flask(__name__)

# Initialize Databricks client for token generation
w = WorkspaceClient()

# Custom connection class that generates fresh OAuth tokens
class OAuthConnection(psycopg.Connection):
    @classmethod
    def connect(cls, conninfo='', **kwargs):
        # Generate a fresh OAuth token for each connection (tokens are workspace-scoped)
        endpoint_name = os.environ["ENDPOINT_NAME"]
        credential = w.postgres.generate_database_credential(endpoint=endpoint_name)
        kwargs['password'] = credential.token
        return super().connect(conninfo, **kwargs)

# Configure connection parameters
username = os.environ["PGUSER"]
host = os.environ["PGHOST"]
port = os.environ.get("PGPORT", "5432")
database = os.environ["PGDATABASE"]
sslmode = os.environ.get("PGSSLMODE", "require")

# Create connection pool with automatic token rotation
pool = ConnectionPool(
    conninfo=f"dbname={database} user={username} host={host} port={port} sslmode={sslmode}",
    connection_class=OAuthConnection,
    min_size=1,
    max_size=10,
    open=True
)

@app.route('/')
def hello_world():
    # Use connection from pool (automatically gets fresh token)
    with pool.connection() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT content, created_at FROM notes ORDER BY created_at DESC LIMIT 5")
            notes = cur.fetchall()

    # Display results
    notes_html = "<ul>" + "".join([f"<li>{note[0]} - {note[1]}</li>" for note in notes]) + "</ul>"
    return f'<h1>Hello from Lakebase!</h1><h2>Recent Notes:</h2>{notes_html}'

if __name__ == '__main__':
    app.run(host="0.0.0.0", port=8000)
```

The three key components are:

- `WorkspaceClient`: generates fresh credentials using the SDK.
- `OAuthConnection`: a custom connection class that injects a fresh credential into each connection.
- `ConnectionPool`: manages connections and calls the custom class as needed.

For more information about credential rotation strategies and error handling, see [Token rotation examples](<../authentication/_index.md>).

Update `requirements.txt` to include the required packages:

```
flask
psycopg[binary,pool]
databricks-sdk>=0.81.0
```

Version 0.81.0 or later includes the `generate_database_credential()` method.

### Test locally

Test your app locally to verify the database connection works before deploying. When testing locally, the app runs as your Azure Databricks user account (not the service principal), so change `PGUSER` to your email address in the environment variables below.

Authenticate to your workspace and export environment variables:

```bash
databricks auth login

export PGHOST="<your-endpoint-hostname>"
export PGDATABASE="databricks_postgres"
export PGUSER="your.email@company.com"  # Use YOUR email for local testing, not the service principal
export PGPORT="5432"
export PGSSLMODE="require"
export ENDPOINT_NAME="<your-endpoint-name>"
```

Copy the values from your `app.yaml`, but replace the `PGUSER` value (service principal client ID) with your Azure Databricks email address.

Install dependencies and run the app:

```bash
pip3 install --upgrade -r requirements.txt
python3 app.py
```

Open <http://localhost:8000> in your browser. You should see "Hello from Lakebase!" with your three sample notes. The connection pool automatically generates fresh OAuth tokens when creating new connections. For more details, see [OAuth token authentication](<../authentication/_index.md>).

![Local app output showing "Hello from Lakebase!" with recent notes](<../../_media/lakebase_app_local_test_output_59d178_e5684f.png>)

## Step 4: Deploy and verify

After testing locally, sync your changes to a workspace folder and deploy from that location:

```bash
# Upload files to workspace
databricks sync . /Workspace/Users/<your-email>/my-lakebase-app

# Deploy from the uploaded location
databricks apps deploy <app-name> --source-code-path /Workspace/Users/<your-email>/my-lakebase-app
```

Replace `<your-email>` with your Azure Databricks email address and `<app-name>` with your app name. The `--source-code-path` flag tells the deployment to use your uploaded files instead of the app's default location.

Wait for deployment to complete (2-3 minutes), then access your app at the provided URL. You should see "Hello from Lakebase!" with your sample notes.

## Additional resources

- [Token rotation examples](<../authentication/_index.md>)
- [Databricks Apps](<../../19_Apps/databricks_apps.md>)
