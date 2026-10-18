---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_api/04_Advanced_Data_API_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Data API - Advanced Data API settings

[← Manage the Data API](<03_Manage_the_Data_API.md>) · [Row-level security →](<05_Row_level_security.md>) · section 4/6 of [Lakebase Data API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Use the Lakebase Data API to interact with your Postgres database through a RESTful HTTP interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Advanced settings** section on the **API** tab in the Lakebase App controls the security, performance, and behavior of your Data API endpoint.

### Exposed schemas

**Default:** `public`

Defines which PostgreSQL schemas are exposed as REST API endpoints. By default, only the `public` schema is accessible. If you use other schemas (for example, `api`, `v1`), select them from the drop-down list to add them.

Note

**Permissions apply:** Adding a schema here exposes the endpoints, but the database role used by the API must still have `USAGE` privileges on the schema and `SELECT` privileges on the tables.

### Maximum rows

**Default:** Empty

Enforces a hard limit on the number of rows to return in a single API response. This prevents accidental performance degradation from large queries. Clients should use pagination limits to retrieve data within this threshold. This also prevents unexpected egress costs from large data transfers.

### CORS allowed origins

**Default:** Empty (Allows all origins)

Controls which web domains can fetch data from your API using a browser.

- **Empty:** Allows `*` (any domain). Useful for development.
- **Production:** List your specific domains (for example, `https://myapp.com`) to prevent unauthorized websites from querying your API.

### OpenAPI specification

**Default:** Disabled

Controls whether an auto-generated OpenAPI 3 schema is available at `/openapi.json`. This schema describes your tables, columns, and REST endpoints. When enabled, you can use it to:

- Generate API documentation (Swagger UI, Redoc)
- Build typed client libraries (TypeScript, Python, Go)
- Import your API into Postman
- Integrate with API gateways and other OpenAPI-based tools

### Server timing headers

**Default:** Disabled

When enabled, the Data API includes `Server-Timing` headers in each response. These headers show how long different parts of the request took to process (for example, database execution time and internal processing time). You can use this information to debug slow queries, measure performance, and troubleshoot latency issues in your application.

Note

After making changes to any advanced settings, click **Save** to apply them.
