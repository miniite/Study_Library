---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/tutorial_databricks_apps_autoscaling/03_Step_2_Configure_database_authenti"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect a custom Databricks app to Lakebase - Step 2: Configure database authentication and schema

[← Step 1: Create your app and database](<02_Step_1_Create_your_app_and_databas.md>) · [Step 3: Build and configure your application →](<04_Step_3_Build_and_configure_your_ap.md>) · section 3/4 of [Connect a custom Databricks app to Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to connect a Databricks app to Lakebase using service principal authentication with automatic OAuth token rotation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a Postgres role for your app's service principal with OAuth authentication, then create a sample table with data for your app to display.

### Set up OAuth authentication

In your Lakebase project, open the SQL Editor and run these commands. The `databricks_auth` extension enables OAuth authentication. With it, your Postgres roles accept Databricks tokens instead of traditional passwords:

```sql
-- Enable the Databricks authentication extension
CREATE EXTENSION IF NOT EXISTS databricks_auth;

-- Create a Postgres role for your app's service principal
-- Replace the UUID below with your DATABRICKS_CLIENT_ID from Step 1
SELECT databricks_create_role('<DATABRICKS_CLIENT_ID>', 'SERVICE_PRINCIPAL');

-- Grant necessary permissions (use the same DATABRICKS_CLIENT_ID)
GRANT CONNECT ON DATABASE databricks_postgres TO "<DATABRICKS_CLIENT_ID>";
GRANT CREATE, USAGE ON SCHEMA public TO "<DATABRICKS_CLIENT_ID>";
```

Replace `<DATABRICKS_CLIENT_ID>` with your app's `DATABRICKS_CLIENT_ID` value. The service principal can now authenticate using OAuth tokens that Azure Databricks automatically manages. For details, see [Create an OAuth role for a Azure Databricks identity](<../postgres_roles/_index.md>).

### Create database schema

Create a sample table with explicit permissions for your service principal (service principals don't inherit default schema permissions):

```sql
-- Create a sample table
CREATE TABLE notes (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Grant permissions to your app's service principal (use your DATABRICKS_CLIENT_ID)
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE notes TO "<DATABRICKS_CLIENT_ID>";

-- Insert sample data
INSERT INTO notes (content) VALUES
   ('Welcome to Lakebase!'),
   ('This app connects to Postgres'),
   ('Data fetched from your database');
```

Replace `<DATABRICKS_CLIENT_ID>` with your `DATABRICKS_CLIENT_ID` value.
