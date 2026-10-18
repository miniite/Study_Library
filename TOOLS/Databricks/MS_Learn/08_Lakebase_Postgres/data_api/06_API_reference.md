---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_api/06_API_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Data API - API reference

[← Row-level security](<05_Row_level_security.md>) · [overview ↑](<_index.md>) · section 6/6 of [Lakebase Data API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Use the Lakebase Data API to interact with your Postgres database through a RESTful HTTP interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section assumes you've completed the setup steps, configured permissions, and implemented row-level security. The following sections provide reference information for using the Data API, including common operations, advanced features, security considerations, and compatibility details.

### Basic operations

#### Query records

Retrieve records from a table using HTTP GET:

```bash
curl -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/clients"
```

Example response:

```json
[
  { "id": 1, "name": "Acme Corp", "email": "contact@acme.com", "company": "Acme Corporation", "phone": "+1-555-0101" },
  {
    "id": 2,
    "name": "TechStart Inc",
    "email": "hello@techstart.com",
    "company": "TechStart Inc",
    "phone": "+1-555-0102"
  }
]
```

#### Filter results

Use query parameters to filter results. This example retrieves clients with `id` greater than or equal to 2:

```bash
curl -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/clients?id=gte.2"
```

Example response:

```json
[
  { "id": 2, "name": "TechStart Inc", "email": "hello@techstart.com" },
  { "id": 3, "name": "Global Solutions", "email": "info@globalsolutions.com" }
]
```

#### Select specific columns and join tables

Use the `select` parameter to retrieve specific columns and join related tables:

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

#### Insert records

Create new records using HTTP POST:

```bash
curl -X POST \
  -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "New Client",
    "email": "newclient@example.com",
    "company": "New Company Inc",
    "phone": "+1-555-0104"
  }' \
  "$REST_ENDPOINT/public/clients"
```

#### Update records

Update existing records using HTTP PATCH:

```bash
curl -X PATCH \
  -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"phone": "+1-555-0199"}' \
  "$REST_ENDPOINT/public/clients?id=eq.1"
```

#### Delete records

Delete records using HTTP DELETE:

```bash
curl -X DELETE \
  -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/clients?id=eq.5"
```

### Advanced features

#### Pagination

Control the number of records returned using the `limit` and `offset` parameters:

```bash
curl -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/tasks?limit=10&offset=0"
```

#### Sorting

Sort results using the `order` parameter:

```bash
curl -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/tasks?order=due_date.desc"
```

#### Complex filtering

Combine multiple filter conditions:

```bash
curl -H "Authorization: Bearer $DBX_OAUTH_TOKEN" \
  "$REST_ENDPOINT/public/tasks?status=eq.in_progress&priority=eq.high"
```

Common filter operators:

- `eq` - equals
- `gte` - greater than or equal
- `lte` - less than or equal
- `neq` - not equal
- `like` - pattern matching
- `in` - matches any value in list

For more information about supported query parameters and API features, see the [PostgREST API reference](https://postgrest.org/en/stable/references/api.html). For Lakebase-specific compatibility information, see [PostgREST compatibility](<_index.md>).

### Feature compatibility reference

The Lakebase Data API is fully compatible with the PostgREST specification, including resource embedding (foreign key and computed relationships, inner/left join hints), response formats (JSON, CSV, GeoJSON, custom media types), filtering, pagination, counting modes (`exact`, `planned`, `estimated`), request preferences (`handling`, `timezone`, `tx`), query plan exposure, and RPC features.

The following PostgREST features are not applicable or not available in the Lakebase environment:

#### Authentication

| Feature | Status | Details |
| --- | --- | --- |
| JWT configuration | Not applicable | The Lakebase Data API uses Azure Databricks OAuth tokens instead of JWT authentication. JWT-specific configuration options (custom secrets, RS256 keys, audience validation) are not available. |

#### Advanced configuration

| Feature | Status | Details |
| --- | --- | --- |
| Application settings (GUCs) | Not supported | Passing custom configuration values to database functions via PostgreSQL GUCs is not supported. |
| Pre-request function | Not supported | The `db-pre-request` configuration that allows specifying a database function to run before each request is not supported. |

#### Observability

| Feature | Status | Details |
| --- | --- | --- |
| Trace header propagation | Not applicable | Lakebase implements its own observability features instead of PostgREST's X-Request-Id and custom trace header propagation. |

For more information about PostgREST features, see the [PostgREST documentation](https://postgrest.org/en/stable/).

### Security considerations

The Data API enforces your database's security model at multiple levels:

- **Authentication**: All requests require valid OAuth token authentication
- **Role-based access**: Database-level permissions control which tables and operations users can access
- **Row-level security**: RLS policies enforce fine-grained access control, restricting which specific rows users can see or modify
- **User context**: The API assumes the authenticated user's identity, ensuring database permissions and policies apply correctly

#### Recommended security practices

For production deployments:

1. **Implement row-level security**: Use RLS policies to restrict data access at the row level. This is especially important for multi-tenant applications and user-owned data. See [Row-level security](<_index.md>).
2. **Grant minimal permissions**: Only grant the permissions users need (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) on specific tables rather than granting broad access.
3. **Use separate roles per application**: Create dedicated roles for different applications or services rather than sharing a single role.
4. **Audit access regularly**: Review granted permissions and RLS policies periodically to ensure they match your security requirements.

For information about managing roles and permissions, see:

- [Manage Postgres roles](<../postgres_roles/_index.md>)
- [Manage permissions](<../manage_roles_permissions.md>)
