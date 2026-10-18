---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/01_Create_Postgres_roles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Create Postgres roles

[← overview](<_index.md>) · [Create Postgres roles - Create an OAuth role for Azure Databricks identities →](<02_Create_Postgres_roles_Create_an_OA.md>) · section 1/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase supports two types of Postgres roles for database access:

- **OAuth roles for Azure Databricks identities:** Create these using the Lakebase UI, the `databricks_auth` extension with SQL, or the Python SDK and REST API. Enables Azure Databricks identities (users, service principals, and groups) to connect using OAuth tokens.
- **Native Postgres password roles:** Create these using the Lakebase UI, SQL, or the Python SDK and REST API. Use any valid role name with password authentication.

For guidance on choosing the type of role to use, see [Authentication overview](<../authentication/01_Overview.md#overview>). Each is designed for different use cases.
