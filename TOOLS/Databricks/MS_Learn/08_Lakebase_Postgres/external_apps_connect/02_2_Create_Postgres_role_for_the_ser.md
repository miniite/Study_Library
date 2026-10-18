---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_connect/02_2_Create_Postgres_role_for_the_ser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using SDK - 2. Create Postgres role for the service principal

[← How it works](<01_How_it_works.md>) · [5. Add connection code →](<03_5_Add_connection_code.md>) · section 2/4 of [Connect external app to Lakebase using SDK](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Connect external applications to Lakebase using the Databricks SDK with OAuth token rotation (Python, Java, Go)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create an OAuth role for the service principal. You can do this in the Lakebase UI (using the **Add role** dialog's **OAuth** tab) or in the Lakebase SQL Editor using the client ID from step 1 (not the display name; role name is case-sensitive):

```sql
-- Enable the auth extension (if not already enabled)
CREATE EXTENSION IF NOT EXISTS databricks_auth;

-- Create OAuth role using the service principal client ID
SELECT databricks_create_role('{client-id}', 'SERVICE_PRINCIPAL');

-- Grant database permissions
GRANT CONNECT ON DATABASE databricks_postgres TO "{client-id}";
GRANT USAGE ON SCHEMA public TO "{client-id}";
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO "{client-id}";
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO "{client-id}";
```

Replace `{client-id}` with your service principal client ID. See [Create OAuth roles](<../postgres_roles/_index.md>).

## 3. Get connection details

From your project in the Lakebase Console, click **Connect**, select branch and endpoint, and note **host**, **database** (usually `databricks_postgres`), and **endpoint name** (format: `projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>`).

Or use the CLI:

```bash
databricks postgres list-endpoints projects/<project-id>/branches/<branch-id>
```

See [Connection strings](<../connection_strings.md>) for details.

## 4. Set environment variables

Set these environment variables before running your application:

```bash
# Databricks workspace authentication
export DATABRICKS_HOST="https://your-workspace.databricks.com"
export DATABRICKS_CLIENT_ID="<service-principal-client-id>"
export DATABRICKS_CLIENT_SECRET="<your-oauth-secret>"

# Lakebase connection details (from step 3)
export ENDPOINT_NAME="projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>"
export PGHOST="<endpoint-id>.database.<region>.cloud.databricks.com"
export PGDATABASE="databricks_postgres"
export PGUSER="<service-principal-client-id>"   # Same UUID as step 1
export PGPORT="5432"
export PGSSLMODE="require"   # Python only
```
