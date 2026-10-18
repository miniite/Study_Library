---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/grant_user_access_tutorial/02_Scenario_Add_a_data_analyst_with_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Grant project and database access to a new user - Scenario: Add a data analyst with read-write access

[← About the two permission systems](<01_About_the_two_permission_systems.md>) · [Alternative: Read-only database access →](<03_Alternative_Read_only_database_acc.md>) · section 2/3 of [Tutorial: Grant project and database access to a new user](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to grant Lakebase project and database access to users, including project permissions and Postgres roles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Let's walk through adding a data analyst named `Alex Lopez` who needs:

- Ability to create and manage branches, computes, and databases (CAN MANAGE)
- Read and write access to tables in the `public` schema of your Postgres database
- Ability to create new tables for analysis

### Step 1: Grant project permissions

First, grant the user CAN MANAGE permission so they can perform project management actions.

1. Navigate to your project in the Lakebase App.
2. Click **Settings** in the left sidebar.
3. Scroll to the **Project permissions** section.
4. Click **Grant permission**.
5. Search for and select the user.
6. Select **CAN MANAGE** permission.
7. Click **Grant**.

![Grant CAN MANAGE permission](<../../_media/grant_project_permissions_4eb333_b50ae5.png>)

**What CAN MANAGE allows:**

- Create and delete branches
- Manage computes and configure project settings
- Create and manage databases and Postgres roles
- Full control over project operations

Note

CAN MANAGE grants full control over the project, including many other actions. **CAN USE** allows viewing and using resources (list, view, get connection URI, and certain branch operations) without full management. For a complete list of all permission levels and specific actions each allows, see [Lakebase project ACLs](<../../26_Security_compliance/access_control/_index.md>).

### Step 2: Create a Postgres role for the user

Now create an OAuth role that allows Alex to authenticate using their Azure Databricks identity with OAuth tokens. As the project owner, you have the necessary permissions to create roles.

1. Open the Lakebase SQL Editor and connect to your project.
2. Create the `databricks_auth` extension (if not already enabled):

   ```sql
   CREATE EXTENSION IF NOT EXISTS databricks_auth;
   ```
3. Use the `databricks_create_role` function to create the OAuth Postgres role for Alex:

   ```sql
   SELECT databricks_create_role('alex.lopez@databricks.com', 'USER');
   ```

This creates an OAuth role that:

- Has the same name as their Azure Databricks identity (`alex.lopez@databricks.com`)
- Can authenticate using OAuth tokens
- Has LOGIN privileges
- Has no database permissions yet (we'll grant these next)

Note

**About OAuth roles:**

- OAuth roles authenticate using time-limited tokens (expire after 1 hour)
- Users get tokens from the Lakebase App connection dialog
- Best for interactive sessions and workspace-integrated workflows
- For more information, see [About authentication](<../authentication/_index.md>)

### Step 3: Grant Postgres database permissions

Now grant Alex the database permissions they need. We'll give them read-write access to the `public` schema.

```sql
-- Grant CONNECT permission on the database
GRANT CONNECT ON DATABASE databricks_postgres TO "alex.lopez@databricks.com";

-- Grant USAGE permission on the public schema (required to access objects in it)
GRANT USAGE ON SCHEMA public TO "alex.lopez@databricks.com";

-- Grant CREATE permission on the public schema (allows creating new tables)
GRANT CREATE ON SCHEMA public TO "alex.lopez@databricks.com";

-- Grant read-write access to all existing tables in public schema
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO "alex.lopez@databricks.com";

-- Grant permissions on future tables (so Alex can access new tables automatically)
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO "alex.lopez@databricks.com";

-- Grant permission to use sequences (needed for SERIAL columns)
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO "alex.lopez@databricks.com";

-- Grant permissions on future sequences
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT USAGE, SELECT ON SEQUENCES TO "alex.lopez@databricks.com";
```

**What these permissions allow:**

- `CONNECT`: Connect to the database
- `USAGE` on schema: Access objects within the schema
- `CREATE` on schema: Create new tables, views, functions
- `SELECT, INSERT, UPDATE, DELETE` on tables: Read and write data
- Sequence permissions: Use auto-incrementing columns

### Step 4: Test the connection

Have Alex verify they can connect and access the database.

**Using the Lakebase SQL Editor:**

1. Alex opens the Lakebase App and navigates to your project.
2. Alex opens the Lakebase SQL Editor.
3. In the SQL Editor, Alex should be able to run the following queries to verify permissions:

   ```sql
   -- Check role memberships
   SELECT rolname FROM pg_roles WHERE rolname = 'alex.lopez@databricks.com';

   -- Verify can read data
   SELECT * FROM your_table LIMIT 5;

   -- Verify can write data
   INSERT INTO your_table (column1, column2) VALUES ('test', 'value');

   -- Verify can create tables
   CREATE TABLE alex_analysis (
       id SERIAL PRIMARY KEY,
       notes TEXT,
       created_at TIMESTAMP DEFAULT NOW()
   );
   ```

**Alternatively, using psql:**

Alex can also connect from external tools like `psql`:

1. From the project dashboard, click **Connect**.
2. Select the branch, compute, and database.
3. From the **Roles** dropdown, select `alex.lopez@databricks.com`.
4. Copy the `psql` connection snippet.
5. Click **Copy OAuth Token** to get an authentication token.
6. Connect using the copied `psql` command and enter the OAuth token when prompted for password.
7. Run the same verification queries shown above.
