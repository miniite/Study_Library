---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_api/02_Set_up_the_Data_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Data API - Set up the Data API

[← Overview](<01_Overview.md>) · [Manage the Data API →](<03_Manage_the_Data_API.md>) · section 2/6 of [Lakebase Data API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use the Lakebase Data API to interact with your Postgres database through a RESTful HTTP interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section guides you through setting up the Data API, from creating required roles to making your first API request.

### Prerequisites

The Data API requires a Lakebase Postgres Autoscaling database project. If you don't have one, see [Get started with database projects](<../get_started.md>).

Tip

If you need sample tables for testing the Data API, create them before enabling the Data API. See [Sample schema](<_index.md>) for a complete example schema.

### Enable the Data API

The Data API makes all database access through a single Postgres role named `authenticator`, which requires no permissions except to log in. When you enable the Data API through the Lakebase App, this role and the necessary infrastructure are created automatically.

To enable the Data API:

1. Navigate to **Data API** page in your project.
2. Click **Enable Data API**.

![Enable Data API button](<../../_media/enable_data_api_753baa_1b130d.png>)

This automatically creates the `authenticator` role, configures the `pgrst` schema, and exposes the `public` schema through the API. You must still configure roles and grant privileges as described below.

Note

If you need to expose additional schemas (beyond `public`), you can modify the exposed schemas in the [Advanced Data API settings](<_index.md>).

### After enabling the Data API

After you enable the Data API, the Lakebase App displays the **Data API** page with two tabs: **API** and **Settings**.

![Data API page showing API URL and security options](<../../_media/data_api_enabled_3d3637_f23599.png>)

The **API** tab provides:

- **API URL**: The REST endpoint URL to use in your application code and API requests. The URL displayed doesn't include the schema, so you must append the schema name (for example, `/public`) to the URL when making API requests.
- **Refresh schema cache**: A button to refresh the API's schema cache after you make changes to your database schema. See [Refresh schema cache](<_index.md>).
- **Protect your data**: Options to enable Postgres row-level security (RLS) for your tables. See [Enable row-level security](<_index.md>).

The **Settings** tab provides options to configure API behavior, such as exposed schemas, maximum rows, CORS settings, and more. See [Advanced Data API settings](<_index.md>).

### Sample schema (optional)

The examples in this documentation use the following schema. You can create your own tables or use this sample schema for testing. Run these SQL statements using the [Lakebase SQL Editor](<../sql_editor.md>) or any SQL client:

```sql
-- Create clients table
CREATE TABLE clients (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  company TEXT,
  phone TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create projects table with foreign key to clients
CREATE TABLE projects (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  client_id INTEGER NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  status TEXT DEFAULT 'active',
  start_date DATE,
  end_date DATE,
  budget DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create tasks table with foreign key to projects
CREATE TABLE tasks (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  project_id INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  status TEXT DEFAULT 'pending',
  priority TEXT DEFAULT 'medium',
  assigned_to TEXT,
  due_date DATE,
  estimated_hours DECIMAL(5,2),
  actual_hours DECIMAL(5,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert sample data
INSERT INTO clients (name, email, company, phone) VALUES
  ('Acme Corp', 'contact@acme.com', 'Acme Corporation', '+1-555-0101'),
  ('TechStart Inc', 'hello@techstart.com', 'TechStart Inc', '+1-555-0102'),
  ('Global Solutions', 'info@globalsolutions.com', 'Global Solutions Ltd', '+1-555-0103');

INSERT INTO projects (name, description, client_id, status, start_date, end_date, budget) VALUES
  ('Website Redesign', 'Complete overhaul of company website with modern design', 1, 'active', '2024-01-15', '2024-06-30', 25000.00),
  ('Mobile App Development', 'iOS and Android app for customer management', 1, 'planning', '2024-07-01', '2024-12-31', 50000.00),
  ('Database Migration', 'Migrate legacy system to cloud database', 2, 'active', '2024-02-01', '2024-05-31', 15000.00),
  ('API Integration', 'Integrate third-party services with existing platform', 3, 'completed', '2023-11-01', '2024-01-31', 20000.00);

INSERT INTO tasks (title, description, project_id, status, priority, assigned_to, due_date, estimated_hours, actual_hours) VALUES
  ('Design Homepage', 'Create wireframes and mockups for homepage', 1, 'in_progress', 'high', 'Sarah Johnson', '2024-03-15', 16.00, 8.00),
  ('Setup Development Environment', 'Configure local development setup', 1, 'completed', 'medium', 'Mike Chen', '2024-02-01', 4.00, 3.50),
  ('Database Schema Design', 'Design new database structure', 3, 'completed', 'high', 'Alex Rodriguez', '2024-02-15', 20.00, 18.00),
  ('API Authentication', 'Implement OAuth2 authentication flow', 4, 'completed', 'high', 'Lisa Wang', '2024-01-15', 12.00, 10.50),
  ('User Testing', 'Conduct usability testing with target users', 1, 'pending', 'medium', 'Sarah Johnson', '2024-04-01', 8.00, NULL),
  ('Performance Optimization', 'Optimize database queries and caching', 3, 'in_progress', 'medium', 'Alex Rodriguez', '2024-04-30', 24.00, 12.00);
```

### Configure user permissions

You must authenticate all Data API requests using Azure Databricks OAuth bearer tokens, which are sent via the `Authorization` header. The Data API restricts access to authenticated Azure Databricks identities, with Postgres governing the underlying permissions.

The `authenticator` role assumes the identity of the requesting user when processing API requests. For this to work, each Azure Databricks identity that accesses the Data API must have a corresponding Postgres role in your database. If you need to add users to your Azure Databricks account first, see [Add users to your account](<../../25_Administration/users/_index.md>).

#### Add Postgres roles

Important

Don't use your database owner account (the Azure Databricks identity who created the Lakebase project) to access the Data API. The `authenticator` role requires the ability to assume your role, and that permission can't be granted for accounts with elevated privileges. Instead, use a service principal (recommended) or a different Azure Databricks user account.

Create the role using the SQL steps below. A role added through the **Roles & Databases > Add role** UI can't be granted to `authenticator`, so the [next step](#grant-permissions) fails with a permission-denied error. See [Troubleshooting](#data-api-troubleshooting).

Using the [Lakebase SQL Editor](<../sql_editor.md>), create a Postgres role for each Azure Databricks identity that needs Data API access:

1. Create the `databricks_auth` extension. Each Postgres database must have its own extension.

   ```sql
   CREATE EXTENSION IF NOT EXISTS databricks_auth;
   ```
2. Use `databricks_create_role` to add a Postgres role for the Azure Databricks identity:

   **For a user:**

   ```sql
   SELECT databricks_create_role('user@databricks.com', 'USER');
   ```

   **For a service principal**, use the application ID (UUID) as the identity name. Find it in your Azure Databricks workspace under **Settings > Identity and access > Service principals**:

   ```sql
   SELECT databricks_create_role('8c01cfb1-62c9-4a09-88a8-e195f4b01b08', 'SERVICE_PRINCIPAL');
   ```

#### Grant permissions to users

Now that you've created corresponding Postgres roles for your Azure Databricks identities, you need to grant permissions to those Postgres roles. These permissions control which database objects (schemas, tables, sequences, functions) each user can interact with via API requests.

Grant permissions using standard SQL `GRANT` statements. This example uses the `public` schema; if you're exposing a different schema, replace `public` with your schema name:

```sql
-- Allow authenticator to assume the identity of the user
GRANT "user@databricks.com" TO authenticator;

-- Allow user@databricks.com to access everything in public schema
GRANT USAGE ON SCHEMA public TO "user@databricks.com";
GRANT SELECT, UPDATE, INSERT, DELETE ON ALL TABLES IN SCHEMA public TO "user@databricks.com";
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO "user@databricks.com";
GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA public TO "user@databricks.com";
```

This example grants full access to the `public` schema for the `user@databricks.com` identity. Replace this with the actual Azure Databricks identity and adjust permissions based on your requirements. For service principals, use the application ID (UUID) as the Postgres role name in `GRANT` statements instead of an email address.

Important

**Implement row-level security**: The permissions above grant table-level access, but most API use cases require row-level restrictions. For example, in multi-tenant applications, users should only see their own data or their organization's data. Use PostgreSQL row-level security (RLS) policies to enforce fine-grained access control at the database level. See [Implement row-level security](<_index.md>).

### Authentication

To access the Data API, you must provide a Azure Databricks OAuth token in the `Authorization` header of your HTTP request. The authenticated Azure Databricks identity must have a corresponding Postgres role (created in the previous steps) that defines its database permissions.

#### Get an OAuth token

Connect to your workspace as the Azure Databricks identity for whom you created a Postgres role in the previous steps and obtain an OAuth token. See [Authentication](<../authentication/_index.md>) for instructions.

### Making a request

With your OAuth token and API URL (available from the **API** tab in the Lakebase App), you can make API requests using curl or any HTTP client. Remember to append the schema name (for example, `/public`) to the API URL. The following examples assume you've exported the `DBX_OAUTH_TOKEN` and `REST_ENDPOINT` environment variables.

Here's an example call with the expected output (using the sample clients/projects/tasks schema):

```bash
curl -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/clients?select=id,name,projects(id,name)&id=gte.2"
```

Example response:

```json
[
  { "id": 2, "name": "TechStart Inc", "projects": [{ "id": 3, "name": "Database Migration" }] },
  { "id": 3, "name": "Global Solutions", "projects": [{ "id": 4, "name": "API Integration" }] }
]
```

For more examples and detailed information about API operations, see the [API reference](<_index.md>) section. For comprehensive details on query parameters and API capabilities, see the [PostgREST API reference](https://postgrest.org/en/stable/references/api.html). For Lakebase-specific compatibility information, see [PostgREST compatibility](<_index.md>).

Before using the API extensively, configure [Row-level security](<_index.md>) to protect your data.
