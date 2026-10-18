---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_api/05_Row_level_security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Data API - Row-level security

[← Advanced Data API settings](<04_Advanced_Data_API_settings.md>) · [API reference →](<06_API_reference.md>) · section 5/6 of [Lakebase Data API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use the Lakebase Data API to interact with your Postgres database through a RESTful HTTP interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row-level security (RLS) policies provide fine-grained access control by restricting which rows users can access in a table.

**How RLS works with the Data API**: When a user makes an API request, the `authenticator` role assumes that user's identity. Any RLS policies defined for that user's role are automatically enforced by PostgreSQL, filtering the data they can access. This happens at the database level, so even if application code tries to query all rows, the database only returns rows the user is permitted to see. This provides defense-in-depth security without requiring filtering logic in your application code.

**Why RLS is critical for APIs**: Unlike direct database connections where you control the connection context, HTTP APIs expose your database to multiple users through a single endpoint. Table-level permissions alone mean that if a user can access the `clients` table, they can access **all** client records unless you implement filtering. RLS policies ensure each user automatically sees only their authorized data.

RLS is essential for:

- **Multi-tenant applications**: Isolate data between different customers or organizations
- **User-owned data**: Ensure users only access their own records
- **Team-based access**: Limit visibility to team members or specific groups
- **Compliance requirements**: Enforce data access restrictions at the database level

**RLS and views**: RLS policies are applied at the table level. You cannot define an RLS policy directly on a view. By default, when a user queries a view, Postgres evaluates RLS policies against the **view owner**, not the querying user. This means that if the view owner is the table owner or a superuser, RLS on the underlying table is effectively bypassed for anyone who can `SELECT` on the view.

To enforce RLS policies against the user actually running the query, create the view with `security_invoker = true`:

```sql
CREATE VIEW my_view WITH (security_invoker = true) AS
SELECT * FROM clients;
```

Or update an existing view:

```sql
ALTER VIEW my_view SET (security_invoker = true);
```

Alternatively, use `FORCE ROW LEVEL SECURITY` on the underlying table so RLS also applies to the table owner:

```sql
ALTER TABLE clients FORCE ROW LEVEL SECURITY;
```

To restrict access to the view itself (controlling who can query it), use Postgres role permissions (`GRANT`/`REVOKE`) rather than RLS policies.

### Enable RLS

You can enable RLS through the Lakebase App or using SQL statements. For instructions on using the Lakebase App, see [Enable row-level security](<_index.md>).

Warning

If you have tables without RLS enabled, the **API** tab in the Lakebase App displays a warning that authenticated users can view all rows in those tables. The Data API interacts directly with your Postgres schema, and because the API is accessible over the internet, it's crucial to enforce security at the database level using PostgreSQL row-level security.

To enable RLS using SQL, run the following command:

```sql
ALTER TABLE clients ENABLE ROW LEVEL SECURITY;
```

### Create RLS policies

After enabling RLS on a table, you must create policies that define access rules. Without policies, users cannot access any rows (all rows are hidden by default).

**How policies work**: When RLS is enabled on a table, users can only see rows that match at least one policy. All other rows are filtered out. Table owners, roles with the `BYPASSRLS` attribute, and superusers can bypass the row security system (though superusers aren't supported on Lakebase).

Note

In Lakebase, `current_user` returns the authenticated user's email address (for example, `user@databricks.com`). Use this in your RLS policies to identify which user is making the request.

**Basic policy syntax:**

```sql
CREATE POLICY policy_name ON table_name
  [TO role_name]
  USING (condition);
```

- **policy\_name**: A descriptive name for the policy
- **table\_name**: The table to apply the policy to
- **TO role\_name**: Optional. Specifies the role for this policy. Omit this clause to apply the policy to all roles.
- **USING (condition)**: The condition that determines which rows are visible

### RLS tutorial

The following tutorial uses the sample schema from this documentation (clients, projects, tasks tables) to show how to implement row-level security.

**Scenario**: You have multiple users who should only see their assigned clients and related projects. Restrict access so that:

- `alice@databricks.com` can only view clients with IDs 1 and 2
- `bob@databricks.com` can only view clients with IDs 2 and 3

**Step 1: Enable RLS on the clients table**

```sql
ALTER TABLE clients ENABLE ROW LEVEL SECURITY;
```

**Step 2: Create a policy for Alice**

```sql
CREATE POLICY alice_clients ON clients
  TO "alice@databricks.com"
  USING (id IN (1, 2));
```

**Step 3: Create a policy for Bob**

```sql
CREATE POLICY bob_clients ON clients
  TO "bob@databricks.com"
  USING (id IN (2, 3));
```

**Step 4: Test the policies**

When Alice makes an API request:

```bash
# Alice's token in the Authorization header
curl -H "Authorization: Bearer $ALICE_TOKEN" \
  "$REST_ENDPOINT/public/clients?select=id,name"
```

Response (Alice only sees clients 1 and 2):

```json
[
  { "id": 1, "name": "Acme Corp" },
  { "id": 2, "name": "TechStart Inc" }
]
```

When Bob makes an API request:

```bash
# Bob's token in the Authorization header
curl -H "Authorization: Bearer $BOB_TOKEN" \
  "$REST_ENDPOINT/public/clients?select=id,name"
```

Response (Bob only sees clients 2 and 3):

```json
[
  { "id": 2, "name": "TechStart Inc" },
  { "id": 3, "name": "Global Solutions" }
]
```

### Common RLS patterns

These patterns cover typical security requirements for the Data API:

**User ownership** - Restricts rows to the authenticated user:

```sql
CREATE POLICY user_owned_data ON tasks
  USING (assigned_to = current_user);
```

**Tenant isolation** - Restricts rows to the user's organization:

```sql
CREATE POLICY tenant_data ON clients
  USING (tenant_id = (
    SELECT tenant_id
    FROM user_tenants
    WHERE user_email = current_user
  ));
```

**Team membership** - Restricts rows to the user's teams:

```sql
CREATE POLICY team_projects ON projects
  USING (client_id IN (
    SELECT client_id
    FROM team_clients
    WHERE team_id IN (
      SELECT team_id
      FROM user_teams
      WHERE user_email = current_user
    )
  ));
```

**Role-based access** - Restricts rows based on role membership:

```sql
CREATE POLICY manager_access ON tasks
  USING (
    status = 'pending' OR
    pg_has_role(current_user, 'managers', 'member')
  );
```

**Read-only for specific roles** - Different policies for different operations:

```sql
-- Allow all users to read their assigned tasks
CREATE POLICY read_assigned_tasks ON tasks
  FOR SELECT
  USING (assigned_to = current_user);

-- Only managers can update tasks
CREATE POLICY update_tasks ON tasks
  FOR UPDATE
  TO "managers"
  USING (true);
```

### Additional resources

For comprehensive information about implementing RLS, including policy types, security best practices, and advanced patterns, see the [PostgreSQL Row Security Policies documentation](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).

For more information about permissions, see [Manage permissions](<../manage_roles_permissions.md>).
