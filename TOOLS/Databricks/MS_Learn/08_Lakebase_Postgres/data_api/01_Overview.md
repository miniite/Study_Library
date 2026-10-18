---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_api/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Data API - Overview

[← overview](<_index.md>) · [Set up the Data API →](<02_Set_up_the_Data_API.md>) · section 1/6 of [Lakebase Data API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use the Lakebase Data API to interact with your Postgres database through a RESTful HTTP interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Data API automatically generates RESTful endpoints based on your database schema. Each table in your database becomes accessible through HTTP requests, enabling you to:

- **Query data** using HTTP GET requests with flexible filtering, sorting, and pagination
- **Insert records** using HTTP POST requests
- **Update records** using HTTP PATCH or PUT requests
- **Delete records** using HTTP DELETE requests
- **Execute functions as RPCs** using HTTP POST requests

This approach eliminates the need to write and maintain custom API code, allowing you to focus on your application logic and database schema.

### PostgREST compatibility

The Lakebase Data API is compatible with the [PostgREST](https://postgrest.org/) specification. You can:

- Use existing PostgREST client libraries and tools
- Follow PostgREST conventions for filtering, ordering, and pagination
- Adapt documentation and examples from the PostgREST community

Note

The Lakebase Data API is Azure Databricks' implementation designed to be compatible with the PostgREST specification. Because the Data API is an independent implementation, some PostgREST features that aren't applicable to the Lakebase environment aren't included. For details on feature compatibility, see [Feature compatibility reference](<06_API_reference.md#feature-compatibility-reference>).

For comprehensive details on API features, query parameters, and capabilities, see the [PostgREST API reference](https://postgrest.org/en/stable/references/api.html).

## Use cases

The Lakebase Data API is ideal for:

- **Web applications**: Build frontends that directly interact with your database through HTTP requests
- **Microservices**: Create lightweight services that access database resources via REST APIs
- **Serverless architectures**: Integrate with serverless functions and edge computing platforms
- **Mobile applications**: Provide mobile apps with direct database access through a RESTful interface
- **Third-party integrations**: Enable external systems to read and write data securely
